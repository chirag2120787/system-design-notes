# Circuit breaker

## Problem

When a dependency becomes slow or fails, callers keep sending requests and waiting for timeouts. Threads and connections pile up, latency spreads upstream, and one failing service takes down its callers. Retrying makes it worse by adding load to a system that is already struggling.

## Solution

Wrap calls to the dependency in a state machine that tracks recent failures and stops calling when the dependency is clearly unhealthy.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate above threshold
    Open --> HalfOpen: after cool-down period
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: a trial call fails
```

- **Closed:** calls pass through; failures and slow calls are counted over a sliding window (count- or time-based).
- **Open:** calls fail immediately without touching the dependency. The caller uses a fallback: cached data, a default, a degraded feature, or a fast error.
- **Half-open:** after a cool-down, a small number of trial calls are let through. Success closes the breaker; failure reopens it.

Essentials:

- Count slow calls as failures. A dependency that answers in 10 seconds is effectively down.
- Require a minimum number of calls before evaluating the failure rate, so two failures out of three calls at night do not open the breaker.
- One breaker per dependency (and sometimes per endpoint or shard), not one global breaker.
- Combine with timeouts, bounded retries with jitter, and bulkheads (separate connection pools). A breaker without a timeout never sees the failure.
- Emit state changes as metrics and alert on them; an open breaker is an incident signal.

Libraries: Resilience4j (JVM), Polly (.NET), and service meshes such as Istio/Envoy (outlier detection at the proxy level).

## When to use

- Remote calls to dependencies that can fail or slow down independently: other services, third-party APIs, caches.
- When a meaningful fallback exists, or failing fast is better than waiting.

## When not to use

- Calls to local, in-process resources, where failures are not transient.
- Where every call must be attempted, e.g. a write that is already protected by a durable queue and retries. Let the queue absorb the outage instead.
- As a substitute for capacity planning or fixing the dependency. The breaker contains damage; it does not remove the cause.

Used in: [URL shortener](../designs/01-url-shortener.md), [payments ledger](../designs/02-payments-ledger.md), [rate limiter](../designs/03-rate-limiter.md).
