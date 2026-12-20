# Idempotency keys

## Problem

Networks fail in ambiguous ways. A client that sends `POST /payments` and times out cannot know whether the server processed it. Retrying risks doing the work twice; not retrying risks not doing it at all. `GET`, `PUT` and `DELETE` are idempotent by HTTP semantics; `POST` is not.

## Solution

The client generates a unique key (a UUID) per logical operation and sends it with every attempt, typically as an `Idempotency-Key` header. The server records the key and the outcome, and returns the recorded outcome for any repeat.

Server-side flow:

1. Insert `(client_id, key, request_hash, status = in_progress)` with a unique constraint. If the insert succeeds, you own the request.
2. If the key exists and is `completed`, return the stored status code and body.
3. If it exists and is `in_progress`, return `409 Conflict` (with `Retry-After`) rather than processing concurrently.
4. If the stored request hash differs from the current one, the client reused a key for a different request: return `422`.
5. On completion, store the response and mark `completed`, ideally in the same transaction as the business change.

Essentials:

- Scope keys per client or account, never globally.
- Keep keys longer than the longest client retry window (often 24 hours to a few days).
- Use a lease (`locked_until`) so a crashed request does not block the key forever, and make the handler resumable from whatever state it reached.
- Propagate idempotency downstream: send your own stable key to external providers, and make internal consumers deduplicate on message ID.
- Decide which errors to store. Store final outcomes (success, validation failure, declined). Do not store transient failures (timeouts, `503`), so the retry can actually retry.

## When to use

- Any operation that creates something or moves value: payments, orders, transfers, sending messages.
- Message consumers in at-least-once systems (the message ID is the key).
- Public APIs where you do not control client retry behaviour.

## When not to use

- Operations that are already naturally idempotent (`PUT` of a full resource, setting a status to a fixed value). Adding a key table only adds a write.
- Pure reads.
- High-volume, low-value writes where an occasional duplicate is harmless and cheaper than a lookup per request (telemetry, view counters).

Used in: [URL shortener](../designs/01-url-shortener.md), [payments ledger](../designs/02-payments-ledger.md), [order processing](../designs/04-order-processing-outbox-saga.md).
