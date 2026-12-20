# Transactional outbox

## Problem

A service changes its database and must publish an event about that change. Writing to the database and to the message broker are two separate operations with no shared transaction. If the process fails between them, you either lose the event (state changed, nobody told) or publish a phantom event (event sent, state change rolled back).

## Solution

Write the event into an `outbox` table **in the same local database transaction** as the state change. A separate relay reads committed outbox rows and publishes them to the broker.

```mermaid
flowchart LR
    H["Request handler"] -->|"one transaction"| DB[("Service DB<br/>business tables + outbox")]
    R["Relay<br/>(CDC or poller)"] -->|"reads committed rows"| DB
    R -->|"publishes"| B[["Message broker"]]
```

Relay options:

- **Change data capture** (e.g. Debezium reading the PostgreSQL WAL or MySQL binlog). Low latency, no polling load, preserves commit order. Requires Kafka Connect or similar, plus monitoring of replication lag.
- **Polling publisher.** `SELECT ... FOR UPDATE SKIP LOCKED` in batches, publish, then delete or mark. Simple, but adds load and latency, and parallel pollers can reorder events for one aggregate unless you partition the work by aggregate.

Essentials:

- Use the aggregate ID as the message key so events for one entity stay ordered.
- Delivery is **at least once**. Consumers must deduplicate (store processed message IDs) or be naturally idempotent.
- Clean up published rows continuously; a growing outbox slows inserts and polling.

## When to use

- Any service that must publish events reliably after changing its own database.
- Sagas, where each step's state change and the command or event that triggers the next step must be atomic.
- Integration events consumed by other teams, where losing one means silent data drift.

## When not to use

- When the event is genuinely best-effort (analytics pings, cache warm-up hints). Publishing directly is simpler.
- When the database is not the source of truth, for example a service whose state *is* the event log (event sourcing on Kafka). Then the log append is the single write and there is nothing to make atomic.
- When the datastore cannot write the outbox row atomically with the business data (some key-value stores without multi-item transactions). Use the store's native change stream instead, such as DynamoDB Streams.

Used in: [payments ledger](../designs/02-payments-ledger.md), [order processing](../designs/04-order-processing-outbox-saga.md).
