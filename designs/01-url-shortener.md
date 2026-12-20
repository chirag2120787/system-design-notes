# URL shortener at scale

A URL shortener is the most common warm-up question in system design interviews, which is exactly why it is worth doing carefully. The happy path is trivial. The interesting parts are generating keys without coordination, serving a very read-heavy workload with low latency, choosing redirect semantics deliberately, and keeping analytics off the critical path.

## 1. Requirements

### Functional

- Create a short link for a long URL. Optionally accept a custom alias (`/summer-sale`).
- Redirect `GET /{key}` to the long URL.
- Links can have an expiry time and can be disabled by the owner or by abuse handling.
- Owners see click counts per link, broken down by day, country and referrer.

### Non-functional

| Quality | Target |
| --- | --- |
| Redirect latency | p99 < 50 ms at the edge for cached keys, < 100 ms uncached |
| Availability (redirects) | 99.99%. A broken short link breaks every page that embeds it. |
| Availability (creation) | 99.9%. Creation can degrade more gracefully than redirects. |
| Durability | A created link must never be lost or silently changed. |
| Key properties | Short (7 chars), URL-safe, not guessable by enumeration |
| Analytics freshness | Minutes, not seconds |

Out of scope: link-in-bio pages, QR code rendering, A/B destination splitting.

## 2. Back-of-envelope estimates

Assume 100 million new links per month and a read:write ratio of 100:1.

- **Writes:** 100M / (30 × 86,400 s) ≈ 40 links/s average. Assume peaks of 5x: **~200 writes/s**.
- **Reads:** 40 × 100 = 4,000 redirects/s average. Redirect traffic is spikier (a link in a viral post or a newsletter send), so plan for 5x: **~20,000 redirects/s**.
- **Storage per link:** key (7 B) + long URL (average ~100 B, max 2 KB) + owner ID, timestamps, flags, metadata ≈ **500 B** including index overhead.
- **Storage over 5 years:** 100M × 12 × 5 = 6 billion links × 500 B = **~3 TB**. Large for a single relational node to handle comfortably with indexes and replicas, small for a distributed key-value store.
- **Key space:** base62 with 7 characters gives 62^7 ≈ **3.5 × 10^12** keys. After 5 years we use 6 × 10^9 of them, a fill ratio of about 0.17%.
- **Cache working set:** link popularity is heavily skewed. If 10 million links account for almost all traffic on a given day, that is 10M × 500 B = **5 GB**, which fits comfortably in a small Redis cluster or even in process memory per node.
- **Click events:** 20,000/s peak × ~200 B = **4 MB/s** into the analytics pipeline, ~35 GB/day raw at average load before compaction.

Conclusion: this is a read-latency problem with a modest write rate. Storage volume is not the challenge; key generation and caching are.

## 3. API

```http
POST /v1/links
Authorization: Bearer <token>
Idempotency-Key: 6f1c2b7e-...
Content-Type: application/json

{ "url": "https://example.com/very/long/path?x=1", "alias": "summer-sale", "expiresAt": "2027-06-30T00:00:00Z" }

201 Created
{ "key": "summer-sale", "shortUrl": "https://sho.rt/summer-sale", "url": "https://example.com/...", "expiresAt": "2027-06-30T00:00:00Z" }
```

Errors: `400` invalid or disallowed URL, `409` alias taken, `422` URL flagged as malicious, `429` rate limited.

```http
GET /{key}

302 Found
Location: https://example.com/very/long/path?x=1
Cache-Control: private, max-age=300
```

Returns `404` for unknown keys and `410 Gone` for expired or disabled links.

```http
GET /v1/links/{key}/stats?from=2026-12-01&to=2026-12-20&groupBy=day,country
```

The `Idempotency-Key` header on creation means a client that times out and retries gets the same link back instead of two links (see [idempotency keys](../patterns/idempotency-keys.md)).

## 4. Data model

The dominant access pattern is a point lookup by key. Nothing reads links by range on the redirect path. That makes a partitioned key-value or wide-column store (DynamoDB, Cassandra, ScyllaDB) the natural fit, partitioned by `key`.

```text
links
  key            string   PK (partition key)
  long_url       string
  owner_id       string
  created_at     timestamp
  expires_at     timestamp   nullable
  status         enum        active | disabled | flagged
  redirect_type  smallint    302 (default) or 301

links_by_owner          (secondary index or separate table for the dashboard)
  owner_id       PK
  created_at     sort key
  key

click_daily_agg         (analytics store, e.g. ClickHouse)
  key, day, country, referrer_domain, clicks
```

A relational database would also work at this size if you partition the table, and if your team already operates PostgreSQL well, that is a legitimate choice. The key-value store wins on operational simplicity for horizontal growth and on predictable single-digit-millisecond point reads.

## 5. High-level design

```mermaid
C4Container
    title URL shortener - container view

    Person(creator, "Link creator", "Creates and manages short links")
    Person(visitor, "Visitor", "Clicks short links")

    System_Boundary(s, "URL shortener") {
        Container(cdn, "CDN / edge", "CDN", "Terminates TLS and caches redirects briefly")
        Container(redirect, "Redirect service", "Go", "Resolves keys and returns 302")
        Container(api, "Link API", "Go", "Creates, updates and disables links")
        ContainerDb(cache, "Link cache", "Redis", "Hot key to URL mappings")
        ContainerDb(store, "Link store", "DynamoDB or Cassandra", "Authoritative key to URL mapping")
        ContainerQueue(bus, "Click stream", "Kafka", "Raw click events")
        Container(agg, "Analytics aggregator", "Flink or Kafka Streams", "Aggregates clicks per key and dimension")
        ContainerDb(olap, "Analytics store", "ClickHouse", "Aggregated click statistics")
    }

    System_Ext(scanner, "URL reputation service", "Flags malware and phishing URLs")

    Rel(visitor, cdn, "GET /key", "HTTPS")
    Rel(cdn, redirect, "Forwards cache misses", "HTTPS")
    Rel(redirect, cache, "Looks up key")
    Rel(redirect, store, "Reads on cache miss")
    Rel(redirect, bus, "Emits click event", "async")
    Rel(creator, api, "Creates links", "HTTPS")
    Rel(api, scanner, "Checks URL")
    Rel(api, store, "Conditional insert")
    Rel(agg, bus, "Consumes")
    Rel(agg, olap, "Writes aggregates")
    Rel(api, olap, "Reads stats")
```

The redirect service and the link API are separate deployables. They share a data store but have very different load profiles and availability targets; separating them means a bad deploy or a traffic spike on link creation cannot take down redirects.

### Redirect flow

```mermaid
sequenceDiagram
    autonumber
    participant V as Visitor
    participant E as CDN edge
    participant R as Redirect service
    participant C as Redis
    participant S as Link store
    participant K as Kafka

    V->>E: GET /aZ3kQ9x
    alt cached at edge
        E-->>V: 302 Location (from edge cache)
    else edge miss
        E->>R: GET /aZ3kQ9x
        R->>C: GET link:aZ3kQ9x
        alt cache hit
            C-->>R: long URL, status, expiry
        else cache miss
            R->>S: get(key)
            S-->>R: item or not found
            R->>C: SET link:aZ3kQ9x with TTL (negative entry if not found)
        end
        R-)K: click event (key, ts, country, referrer)
        R-->>E: 302 Location, Cache-Control max-age=300
        E-->>V: 302 Location
    end
```

The click event is fire-and-forget from the request's point of view: the service writes it to a local buffer that a background producer flushes to Kafka. The redirect never waits on analytics.

## 6. Deep dives

### 6.1 Key generation

There are three common approaches.

**Hash the URL** (for example, take the first 41 bits of SHA-256, which fit in 7 base62 characters, and base62-encode them). Deterministic, so the same URL always gets the same key, which sounds attractive until you realise two different owners shortening the same URL then share one link and one set of statistics. Truncated hashes also collide, so you need collision handling anyway.

**Counter plus encoding.** A central sequence (or a ticket server handing out ranges of, say, 10,000 IDs to each API instance) is converted to base62. No collisions by construction. Raw counters are enumerable, though: anyone can walk `aaaaaab`, `aaaaaac`, ... and harvest every link, including ones the owner considered private. You can fix that by passing the counter through a keyed bijective permutation (a small Feistel network over the 41-bit space) before encoding, at the cost of more moving parts, plus range allocation that must be durable so a restarted instance never reuses a range.

**Random keys with a conditional insert.** Generate 7 base62 characters from a cryptographically secure random source and write with "insert only if the key does not exist" (`attribute_not_exists(key)` in DynamoDB, `IF NOT EXISTS` in Cassandra). On conflict, generate a new key and retry.

I choose random keys. The maths makes collisions a non-issue: with fill ratio *f*, the probability that one attempt collides is *f*, and the expected number of attempts is 1 / (1 − f). At our 5-year fill ratio of 0.17%, that is 1.0017 attempts on average; the chance of needing three attempts is about 3 in a million. Keys are unguessable, there is no shared counter to coordinate or to lose, and every API instance is stateless.

The cost is the conditional write. In Cassandra, `IF NOT EXISTS` is a lightweight transaction using Paxos, roughly four round trips instead of one. At 200 writes/s that is irrelevant. In DynamoDB, a conditional put costs the same as a normal put.

Custom aliases use the same conditional insert, and a taken alias returns `409` instead of retrying. Aliases and generated keys share one namespace, so reserve a few prefixes or lengths for system paths (`/v1`, `/health`, `/admin`) and maintain a blocklist of offensive words for generated keys.

### 6.2 301 vs 302

A `301 Moved Permanently` is cached by browsers, often indefinitely. Once a visitor's browser has it, later clicks never reach us: we lose analytics, and we can no longer disable a link that turns out to point at malware. A `302 Found` (or `307`) is not cached by default unless the response explicitly allows it.

Default to `302` with `Cache-Control: private, max-age=300`. That lets the browser reuse the redirect for five minutes, absorbs repeated clicks, and still lets a disable take effect within minutes. Offer `301` as an opt-in for owners who explicitly want maximum caching and accept losing statistics. For the CDN, cache redirects for a short period (60–300 s) and purge by key on disable or update.

### 6.3 Caching layers

Three layers, each with a different job:

1. **CDN edge.** Absorbs viral spikes geographically close to the visitor. Short TTL plus purge on change.
2. **Redis.** Shared hot set across redirect instances. 5 GB working set; a three-shard cluster with replicas is plenty. TTL of a few hours with jitter so keys loaded together do not expire together.
3. **Link store.** Authoritative. Single-digit milliseconds for point reads.

**Negative caching matters.** Bots probe random keys constantly. Without caching "not found" for a short time (60 s), each probe goes to the database. Negative entries must be short-lived and must be overwritten on creation, otherwise a newly created key could appear missing for up to a minute; the link API writes the positive entry to Redis after a successful insert.

**Hot keys.** A single viral key can push one Redis shard to its limit. Mitigations: the CDN absorbs most of it; redirect instances keep a tiny in-process LRU (a few thousand entries, 5–10 s TTL), which turns a hot key into one Redis read per instance every few seconds.

### 6.4 Analytics without slowing redirects

Counting clicks with `UPDATE links SET clicks = clicks + 1` on every redirect couples redirect latency to write throughput on a contended row. Instead, the redirect service emits an event and the aggregation happens elsewhere:

- Events go to Kafka, partitioned by key so per-key aggregation is local.
- A stream processor aggregates into one-minute buckets per key, country and referrer domain, and writes to ClickHouse.
- Dashboards query ClickHouse; freshness is a minute or two.

Delivery to Kafka is at-least-once and the local buffer can be lost if an instance crashes. For click statistics that is an acceptable trade: counts are approximate to within a fraction of a percent, and we say so in the product. If the counts were billing-relevant, the trade-off would be different.

**Privacy.** Under GDPR, IP addresses are personal data. Resolve country at the edge, then drop the IP; do not store the raw IP or full user agent in the analytics pipeline. Referrer is reduced to its domain.

### 6.5 Abuse

Short links hide their destination, which makes them attractive for phishing. Check every new URL against a reputation service at creation time, rescan popular links periodically, and support a `flagged` status that returns an interstitial warning page instead of a redirect. Rate-limit creation per account and per IP (see the [rate limiter design](03-rate-limiter.md)).

## 7. Failure modes

| Failure | Effect | Mitigation |
| --- | --- | --- |
| Redis unavailable | All reads go to the link store, latency rises | Store is sized to serve peak reads uncached for short periods; in-process LRU still absorbs hot keys; circuit breaker on Redis calls so timeouts do not stack up |
| Link store partition or region outage | Uncached keys fail | Multi-AZ replication; for 99.99% consider a second region with an async replica. Redirects tolerate slightly stale data, so serving from a replica is acceptable |
| Kafka unavailable | Click events buffer locally, then drop | Bounded buffer, drop oldest, emit a metric. Redirects continue unaffected |
| Bad deploy of redirect service | Broken links everywhere | Canary by percentage of traffic, automated rollback on 5xx rate; the CDN keeps serving cached redirects during the incident |
| Cache stampede on a hot key after expiry | Burst of identical store reads | Request coalescing (single-flight) per key in each instance; TTL jitter |
| Disable not propagating | Malicious link keeps redirecting | Disable writes through to Redis, purges the CDN, and short browser cache TTL bounds the worst case to five minutes |

## 8. Trade-offs

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Key generation | Random 7-char base62 + conditional insert | Counter ranges with permutation | Stateless, unguessable, collision cost negligible at 0.17% fill |
| Redirect status | 302 with short max-age | 301 | Keeps analytics and the ability to disable links |
| Store | Partitioned key-value store | Partitioned PostgreSQL | Access pattern is pure point lookup; horizontal growth is simpler |
| Click counting | Async stream aggregation | Synchronous counter update | Keeps redirect latency independent of analytics load |
| Analytics accuracy | At-least-once, approximate | Exactly-once pipeline | Not billing data; simpler and cheaper |
| Same URL, different owners | Separate keys | Deduplicate by URL hash | Owners need independent stats and lifecycle |

## 9. What I would do differently at 10x scale

At 1 billion new links per month and ~200,000 redirects/s peak:

- **Key length.** 60 billion links over five years is a 1.7% fill ratio for 7 characters. Collisions remain cheap (1.02 expected attempts), but the margin is shrinking. Move new keys to 8 characters (62^8 ≈ 2.2 × 10^14) well before it matters; old keys keep working.
- **Multi-region active-active reads.** Redirects served from the nearest region with replicated link data. Because keys are random and inserts are conditional, writes can stay in a single home region without becoming a bottleneck at ~2,000/s; replication lag of a second or two is acceptable for a new link.
- **Edge resolution.** Push the hottest mappings to the CDN's key-value store or edge compute so the majority of redirects never reach origin at all.
- **Separate the analytics pipeline's storage tier.** Raw events go to object storage (Parquet) for reprocessing; only aggregates live in ClickHouse. Retention policies enforced per tier.
- **Abuse becomes a product area.** At this volume, automated abuse detection (link velocity, destination reputation, account age) needs its own team and service, not a single call at creation time.
