# Distributed rate limiter

A rate limiter protects a service from overload and abuse, and enforces commercial quotas ("the free tier allows 100 requests per minute"). On a single machine it is a counter. Across a fleet of gateway instances, it becomes a question about shared state, clocks, atomicity and what to do when the shared state is unavailable. This design compares the main algorithms, picks token bucket for API quotas, and implements it on Redis with atomic Lua scripts.

## 1. Requirements

### Functional

- Limit requests per API key, per rule. A rule has a scope (API key, user, IP, or global), an optional endpoint pattern, a limit and a period. Example: `key=*, endpoint=POST /v1/orders, 50 per second, burst 100`.
- Multiple rules can apply to one request; the request is allowed only if all of them allow it.
- Different limits per plan (free, pro, enterprise), changeable without a deploy.
- Rejected requests get `429 Too Many Requests` with `Retry-After`. All responses carry remaining-quota headers.
- Some requests cost more than one unit (a bulk export costs 10).

### Non-functional

| Quality | Target |
| --- | --- |
| Added latency | p99 < 2 ms per request |
| Accuracy | Within a few percent of the configured limit across the fleet. Strict exactness is not required for API quotas. |
| Availability | The limiter must never be the reason the API is down. |
| Scale | 500,000 requests/s peak across ~200 gateway instances, ~1 million active keys |

Out of scope: DDoS protection at the network layer (that belongs at the CDN or load balancer, well before any per-key logic), and billing for usage.

## 2. Back-of-envelope estimates

- **Limiter checks:** one per request per applicable rule. With an average of 1.5 rules per request: 500k × 1.5 = **750k checks/s** peak.
- **Redis throughput:** a single Redis process executes commands on one thread. A short Lua script doing a hash read and write typically sustains on the order of 50–100k executions/s per shard on decent hardware, depending on payload and network. 750k / 75k ≈ 10, so **~12–16 primary shards** with headroom, each with a replica.
- **Memory, token bucket:** one small hash per key per rule (two fields plus key overhead) ≈ 100–150 B. 1M keys × 1.5 rules × 150 B ≈ **225 MB**. Trivial.
- **Memory, sliding window log:** one sorted-set entry per request in the window. A key limited to 1,000 requests/minute holds up to 1,000 entries at ~60–100 B each, so ~80 KB per busy key. 1M keys at that level would be ~80 GB. This rules the log approach out for large limits.
- **Network:** each check is a ~200 B request and ~50 B reply: 750k × 250 B ≈ **190 MB/s** across the cluster. Fine within one availability zone, worth noting across zones.

Conclusion: state is small, throughput is the main sizing factor, and the per-key memory profile decides the algorithm.

## 3. Algorithms compared

**Fixed window counter.** Count requests in the current calendar window (`INCR key:2026-12-20T10:15`). O(1) state and trivially atomic. The flaw: a client can send the full limit at 10:15:59 and again at 10:16:00, so up to 2x the limit passes in a two-second span.

**Sliding window log.** Store a timestamp per request; count timestamps newer than `now − period`. Exact, but memory grows with the limit, as computed above. Good for low limits where exactness matters (five login attempts per 15 minutes).

**Sliding window counter.** Keep counts for the current and previous fixed windows and estimate the rolling count as `prev × (1 − elapsed_fraction) + current`. O(1) state and it removes most of the boundary burst. It assumes requests in the previous window were evenly spread. For realistic traffic the error is small; under deliberately adversarial timing it can still admit more than the limit, though it is much harder to exploit than a fixed window.

**Token bucket.** A bucket holds up to `capacity` tokens and refills at `rate` tokens per second. Each request removes `cost` tokens or is rejected. State is two numbers: tokens and last-refill timestamp. It expresses two things product people actually want, a sustained rate and an allowed burst, with two parameters. Refill is computed lazily on each request, so nothing runs in the background.

**Leaky bucket (as a queue).** Requests enter a queue that drains at a constant rate. It smooths output, which suits traffic shaping towards a fragile downstream, but it adds latency instead of rejecting, which is wrong for a public API.

**GCRA (generic cell rate algorithm).** Mathematically equivalent to a token bucket but stores a single "theoretical arrival time". Slightly less state and arithmetic; harder to explain. A fine implementation choice if you want it.

| Algorithm | State per key | Burst control | Accuracy | Best fit |
| --- | --- | --- | --- | --- |
| Fixed window | 1 counter | Poor (2x at boundary) | Low | Coarse daily quotas |
| Sliding window log | O(limit) | Exact | Exact | Small limits, security-sensitive |
| Sliding window counter | 3 numbers | Good | Approximate | General "N per period" limits |
| Token bucket | 2 numbers | Explicit, configurable | Exact for the model | API quotas with bursts |
| Leaky bucket queue | Queue | Smooths completely | Exact | Shaping traffic to a downstream |

**Decision:** token bucket for API quotas, because burst plus sustained rate maps directly to plan definitions and state is O(1). Sliding window counter for rules naturally phrased as "N per period" (for example "1,000 emails per hour"), where the product wants that exact framing. Sliding window log only for low-volume security rules such as login attempts.

## 4. API

The limiter is a library inside the gateway, not a network service of its own (see 6.1). Its interface:

```text
check(rules: List<Rule>, subject: Subject, cost: int) -> Decision

Decision {
  allowed: bool
  limit: int            // of the most restrictive rule
  remaining: int
  retryAfterMs: int     // 0 when allowed
  ruleId: string        // which rule decided
}
```

HTTP behaviour at the gateway:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
RateLimit-Policy: "burst";q=100;w=1
RateLimit: "burst";r=0;t=2
Content-Type: application/problem+json

{ "type": "https://api.example.com/problems/rate-limited", "title": "Too many requests", "status": 429, "detail": "Limit of 50 requests per second exceeded for rule orders-write." }
```

`Retry-After` is standard HTTP (RFC 9110). The `RateLimit` and `RateLimit-Policy` fields follow the IETF HTTPAPI working group draft; many APIs still use the older `X-RateLimit-Limit/Remaining/Reset` convention, and sending both during a transition is reasonable.

Rules are managed through an admin API backed by a small database and pushed to gateways:

```http
PUT /admin/v1/rules/orders-write
{ "match": { "method": "POST", "path": "/v1/orders" }, "scope": "api_key",
  "algorithm": "token_bucket", "capacity": 100, "refillPerSecond": 50,
  "overrides": { "plan:enterprise": { "capacity": 1000, "refillPerSecond": 500 } } }
```

## 5. Data model

Rules live in PostgreSQL (low volume, needs history and review). Gateways cache the full rule set in memory and refresh it on change notifications plus a periodic poll, so a configuration outage never blocks request handling.

Limiter state lives in Redis Cluster:

```text
Key:   rl:{<scope-value>}:<rule-id>        e.g. rl:{ak_7f3c}:orders-write
Type:  hash
Token bucket fields:     tokens (float), ts (ms)
Sliding counter fields:  start (ms), cur (int), prev (int)
TTL:   time to refill completely (token bucket) or 2 × window (sliding counter)
```

The curly braces are a Redis Cluster **hash tag**: only the part inside braces is hashed to pick the slot, so all rules for one API key land on the same shard. That allows a future multi-rule script to touch several keys atomically. The trade-off is that one extremely busy key concentrates on one shard (see hot keys in 6.4).

## 6. High-level design

```mermaid
C4Container
    title Distributed rate limiter - container view

    Person(dev, "API client", "Calls the public API with an API key")
    Person(ops, "Platform engineer", "Manages rate limit rules")

    System_Boundary(rl, "API platform") {
        Container(lb, "Load balancer", "L7 LB", "Distributes traffic across gateway instances")
        Container(gw, "API gateway", "Envoy plus limiter filter", "Authenticates, applies rate limits, routes")
        ContainerDb(redis, "Limiter state", "Redis Cluster", "Token buckets and window counters")
        Container(admin, "Rules admin API", "Go", "CRUD for rules, publishes changes")
        ContainerDb(rulesdb, "Rules DB", "PostgreSQL", "Rule definitions and audit history")
        Container(svc, "Backend services", "Various", "Business APIs")
    }

    Rel(dev, lb, "Calls", "HTTPS")
    Rel(lb, gw, "Forwards")
    Rel(gw, redis, "EVALSHA token bucket script", "RESP over TCP")
    Rel(gw, svc, "Routes allowed requests", "HTTP or gRPC")
    Rel(ops, admin, "Edits rules", "HTTPS")
    Rel(admin, rulesdb, "Stores rules", "SQL")
    Rel(admin, gw, "Pushes rule set", "gRPC stream")
```

### Request flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Gateway
    participant L as Limiter library
    participant R as Redis shard
    participant B as Backend

    C->>G: POST /v1/orders (API key)
    G->>G: authenticate, resolve plan
    G->>L: check(rules for route, key, cost 1)
    L->>R: EVALSHA token_bucket rl:{ak_7f3c}:orders-write 100 50 1
    R-->>L: allowed 1, remaining 63, retry 0
    alt allowed
        L-->>G: Decision allowed
        G->>B: forward request
        B-->>G: 201 Created
        G-->>C: 201 with RateLimit headers
    else rejected
        L-->>G: Decision rejected, retry after 400 ms
        G-->>C: 429 with Retry-After
    end
    Note over L,R: on Redis timeout (5 ms) apply fail policy of the rule
```

## 7. Deep dives

### 7.1 Library in the gateway, not a separate service

A separate rate limit service (the model of Envoy's global rate limit API) adds a network hop and another fleet to operate, but centralises logic and lets non-Envoy clients use it. Calling Redis directly from a gateway filter keeps the critical path to one round trip, which is how we hit the 2 ms p99 budget. Rule evaluation is local and cheap; only the counter update is remote. If many heterogeneous gateways need the same limits later, extracting the library into a service is straightforward because the Redis data model does not change.

### 7.2 Atomicity: why a Lua script

The naive implementation reads the bucket, computes in the gateway, and writes it back. Two gateways doing that concurrently for the same key both read 1 token and both allow the request. Redis executes a Lua script atomically: no other command runs on that shard while the script runs. That gives us a compare-and-set without locks or retries.

Token bucket:

```lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refill rate (tokens per second), ARGV[3] = cost
local capacity = tonumber(ARGV[1])
local rate     = tonumber(ARGV[2])
local cost     = tonumber(ARGV[3])

local t   = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local state  = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1])
local ts     = tonumber(state[2])
if tokens == nil then
  tokens = capacity
  ts = now
end

local elapsed = math.max(0, now - ts)
tokens = math.min(capacity, tokens + elapsed * rate / 1000)

local allowed = 0
local retry_ms = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  retry_ms = math.ceil((cost - tokens) * 1000 / rate)
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity * 1000 / rate) + 1000)
return { allowed, math.floor(tokens), retry_ms }
```

Sliding window counter, keeping both windows in one hash so the script touches a single declared key (a requirement for Redis Cluster, where scripts must not compute key names internally):

```lua
-- KEYS[1] = counter key
-- ARGV[1] = limit, ARGV[2] = window (ms), ARGV[3] = cost
local limit  = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local cost   = tonumber(ARGV[3])

local t     = redis.call('TIME')
local now   = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)
local start = now - (now % window)

local h    = redis.call('HMGET', KEYS[1], 'start', 'cur', 'prev')
local s    = tonumber(h[1])
local cur  = tonumber(h[2]) or 0
local prev = tonumber(h[3]) or 0

if s ~= start then
  if s == start - window then prev = cur else prev = 0 end
  cur = 0
end

local weight    = (window - (now - start)) / window
local estimated = prev * weight + cur
local allowed   = 0
if estimated + cost <= limit then
  cur = cur + cost
  allowed = 1
end

redis.call('HSET', KEYS[1], 'start', start, 'cur', cur, 'prev', prev)
redis.call('PEXPIRE', KEYS[1], window * 2)
return { allowed, math.max(0, math.floor(limit - estimated - cost * allowed)) }
```

Details that matter:

- **Time comes from Redis (`TIME`), not from the gateway.** Gateways' clocks drift; using one clock per key avoids buckets refilling at different speeds depending on which gateway handled the request. Since Redis 5, scripts replicate their effects rather than the script itself, so calling `TIME` inside a script is safe.
- **Scripts are loaded once with `SCRIPT LOAD` and invoked with `EVALSHA`**, so each call sends a 40-character hash instead of the script body. Client libraries fall back to `EVAL` on `NOSCRIPT` after a failover.
- **TTL** equals the time to refill a full bucket. An expired key is indistinguishable from a full bucket, so expiry is correct, not just a memory optimisation.

### 7.3 Failure policy: fail open or fail closed

If Redis is slow or unreachable, the gateway must decide without it. The check has a hard timeout of 5 ms. On timeout or error:

- **Fail open** (allow) for ordinary API quotas. Briefly exceeding a quota is far cheaper than rejecting all traffic because of a limiter outage. A local, per-instance token bucket with the limit divided by the number of gateway instances acts as a coarse backstop so a Redis outage does not mean "no limits at all".
- **Fail closed** (reject) for rules that protect security or money: login attempts, password resets, SMS sends (each one costs real money and is a fraud target).

The policy is a property of the rule, not a global switch. A circuit breaker around the Redis client stops spending 5 ms per request on a shard known to be down (see [circuit breaker](../patterns/circuit-breaker.md)).

Redis replication is asynchronous. On failover the replica may be missing the last few hundred milliseconds of updates, so some clients get a slightly fuller bucket than they should. For quotas that is acceptable. For limits that must be exact under failover, Redis is the wrong store.

### 7.4 Hot keys and accuracy at high rates

A single enterprise key sending 50,000 requests/s puts all its load on one shard. Options:

- **Local pre-aggregation.** Each gateway keeps a local bucket for high-volume keys and claims tokens from Redis in batches (for example 100 at a time). Redis load drops by the batch size. Accuracy degrades by at most `batch × number of gateways` tokens of unused lease, which for a key with a 50,000/s limit is a small fraction.
- **Split the key.** Shard one logical bucket into N sub-buckets with `rate / N` each and route by request hash. Simple, but bursts are uneven across sub-buckets.

I apply local leasing only to keys above a configured rate; everyone else uses the direct script.

### 7.5 Multi-region

A global limit across regions requires either cross-region coordination on every request (adds tens of milliseconds, unacceptable) or a split budget. I give each region its own Redis and a share of the limit proportional to its recent traffic, rebalanced every minute by a background job. A client that moves all traffic to one region gets slightly less than its global limit until the next rebalance. Most APIs never need more than that.

## 8. Failure modes

| Failure | Effect | Mitigation |
| --- | --- | --- |
| Redis shard down | Checks for its keys fail | 5 ms timeout, circuit breaker, per-rule fail-open/closed, local backstop bucket, replica promotion |
| Redis failover | Recent updates lost | Accept brief over-admission; sensitive rules use stricter policies |
| Rules service down | No rule changes | Gateways keep last known rule set in memory and on disk |
| Hot key | One shard saturated | Local token leasing for high-rate keys |
| Clock skew between gateways | Uneven refill | All time from Redis `TIME` |
| Misconfigured rule (limit 0) | Legitimate traffic rejected | Rule changes reviewed, staged with shadow mode that logs decisions without enforcing |
| Retry storms from rejected clients | Load amplification | `Retry-After` on every 429; document exponential backoff with jitter in client SDKs |

## 9. Trade-offs

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Algorithm for quotas | Token bucket | Sliding window counter | Burst and rate are explicit parameters; O(1) state |
| State store | Redis Cluster with Lua | Local memory only | Accurate across 200 instances; local-only is off by up to 200x |
| Deployment | Library in gateway | Separate limiter service | One network hop, meets 2 ms budget |
| Time source | Redis server time | Gateway clock | Consistent refill regardless of gateway |
| Failure policy | Per rule | Global fail-open | Quotas and security limits have opposite cost profiles |
| Multi-region | Split budgets per region | Global synchronous counter | Avoids cross-region latency on every request |

## 10. What I would do differently at 10x scale

At 5 million requests/s and 10 million active keys:

- **Make local leasing the default.** One Redis round trip per request across 2,000 gateways means ~7.5M script executions/s and a very large cluster. With batched token leasing for all keys above a low threshold, Redis traffic drops by an order of magnitude, at a bounded and measurable cost in accuracy.
- **Move counters closer to the edge.** Coarse per-IP and per-key limits enforced at the CDN or load balancer drop abusive traffic before it reaches the gateway fleet at all; the gateway enforces only the precise, plan-based quotas.
- **Dedicated limiter tier.** At this scale a purpose-built service with in-memory state, consistent hashing of keys across limiter nodes and replication between them can beat a general-purpose Redis on cost, and lets gateways batch many checks into one call.
- **Usage as a data product.** Decisions stream to an analytics pipeline so product teams can see who hits limits, tune plans, and detect abuse patterns, instead of the limiter being a black box.
