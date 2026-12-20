# Event-driven order processing with the transactional outbox and sagas

Placing an order in an online shop touches several services: orders, inventory, payments, shipping, notifications. Each owns its own database, so there is no single transaction that can cover "reserve stock, authorise payment, confirm order". This design shows how to keep that business process consistent anyway, using two patterns that work well together: the **transactional outbox** to publish events reliably, and an **orchestrated saga** to coordinate the steps and undo them when something fails.

## 1. Requirements

### Functional

- A customer submits an order with one or more lines. The system reserves stock, authorises payment and confirms the order, or rejects it with a clear reason.
- If any step fails, earlier steps are undone: reserved stock is released, payment authorisation is voided.
- Once confirmed, a shipment is created and payment is captured when the parcel ships.
- The customer is notified at each customer-visible state change.
- Customers can cancel an order until it ships.
- Support staff can see where any order is in the process and why it stopped.

### Non-functional

| Quality | Target |
| --- | --- |
| Consistency | Eventual across services, with no lost or phantom steps. Every order ends in a terminal state (confirmed and fulfilled, rejected, or cancelled). |
| Latency | Order accepted (`202`) in p99 < 300 ms. Confirmation within 5 s at p95. |
| Availability | Order submission 99.95%, independent of the availability of downstream services. |
| Durability | No accepted order lost. No event published for a change that rolled back. |
| Observability | Full trace of each order across services. |

Out of scope: pricing and promotions, warehouse picking, returns.

## 2. Back-of-envelope estimates

- **Orders:** 2 million per day ≈ 23/s average. Sales campaigns produce sharp spikes; plan for **~500 orders/s** peak.
- **Messages per order:** roughly 12 commands and events over the lifecycle (order created, reserve, reserved, authorise, authorised, confirmed, create shipment, shipment created, shipped, capture, captured, notifications). Peak: 500 × 12 = **6,000 messages/s**. A modest Kafka cluster (3 brokers) handles this with ease; at ~1 KB per message that is 6 MB/s.
- **Outbox rows:** each service writes its own; the order service writes about four per order. At peak, 2,000 inserts/s into the order service's outbox, deleted or compacted after publishing. The table stays small if cleaned continuously.
- **Saga state:** one row per in-flight order. Most sagas complete in seconds, but orders awaiting shipment stay open for days: 2M/day × 3 days ≈ **6 million** saga rows, about 6 GB at 1 KB each. Fine for PostgreSQL.

Conclusion: throughput is low. The difficulty is correctness: atomic publish, duplicate handling, ordering, and recovery from partial failure.

## 3. API

```http
POST /v1/orders
Idempotency-Key: 9c1e...
{ "customerId": "c_42", "lines": [ { "sku": "SKU-1001", "qty": 2 } ], "paymentMethodToken": "pm_tok_x", "shippingAddressId": "addr_7" }

202 Accepted
Location: /v1/orders/ord_01JF...
{ "orderId": "ord_01JF...", "status": "PENDING" }
```

```http
GET  /v1/orders/{orderId}           -> { "status": "CONFIRMED", "history": [ ... ] }
POST /v1/orders/{orderId}/cancel    -> 202 Accepted
```

Returning `202` is deliberate: the request is durably recorded, but the outcome depends on other services. Clients poll, use server-sent events, or rely on notifications. A synchronous "wait for confirmation" endpoint can be offered on top, with a timeout, but the system does not depend on it.

### Messages

Commands are addressed to one service; events announce facts to anyone interested.

| Topic | Type | Key | Example |
| --- | --- | --- | --- |
| `order.events` | event | orderId | `OrderCreated`, `OrderConfirmed`, `OrderRejected`, `OrderCancelled` |
| `inventory.commands` | command | orderId | `ReserveStock`, `ReleaseStock` |
| `inventory.events` | event | orderId | `StockReserved`, `StockReservationFailed`, `StockReleased` |
| `payment.commands` | command | orderId | `AuthorizePayment`, `VoidAuthorization`, `CapturePayment` |
| `payment.events` | event | orderId | `PaymentAuthorized`, `PaymentDeclined`, `AuthorizationVoided`, `PaymentCaptured` |
| `shipping.commands` | command | orderId | `CreateShipment` |
| `shipping.events` | event | orderId | `ShipmentCreated`, `ShipmentDispatched` |

Every message has an envelope (CloudEvents-style): `id` (UUID), `type`, `source`, `time`, `correlationId` (the orderId), `causationId` (the message that caused this one), and `schemaVersion`. Payloads use Avro or Protobuf with a schema registry enforcing backward compatibility. Keying every topic by `orderId` means all messages about one order land in the same partition and are consumed in order.

## 4. Data model

Order service (PostgreSQL):

```sql
CREATE TABLE orders (
    id            TEXT PRIMARY KEY,
    customer_id   TEXT NOT NULL,
    status        TEXT NOT NULL,   -- PENDING, CONFIRMED, REJECTED, CANCELLED, SHIPPED, COMPLETED
    total_amount  BIGINT NOT NULL,
    currency      CHAR(3) NOT NULL,
    reject_reason TEXT,
    version       INT NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE saga_instances (
    order_id      TEXT PRIMARY KEY REFERENCES orders(id),
    saga_type     TEXT NOT NULL,   -- 'place_order'
    state         TEXT NOT NULL,   -- RESERVING_STOCK, AUTHORIZING, CONFIRMED, COMPENSATING, ...
    data          JSONB NOT NULL,  -- reservation id, authorization id, etc.
    deadline_at   TIMESTAMPTZ,     -- when the current step times out
    version       INT NOT NULL DEFAULT 0,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON saga_instances (deadline_at) WHERE deadline_at IS NOT NULL;

CREATE TABLE outbox (
    id            UUID PRIMARY KEY,
    aggregate_id  TEXT NOT NULL,   -- becomes the Kafka key
    topic         TEXT NOT NULL,
    type          TEXT NOT NULL,
    payload       JSONB NOT NULL,
    headers       JSONB NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE processed_messages (
    consumer      TEXT NOT NULL,
    message_id    UUID NOT NULL,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, message_id)
);
```

Every other service has the same `outbox` and `processed_messages` tables in its own database, plus its domain tables (for inventory: `stock_levels` and `reservations` with an `expires_at`).

## 5. High-level design

```mermaid
C4Container
    title Order processing - container view

    Person(customer, "Customer", "Places and tracks orders")

    System_Boundary(shop, "Shop backend") {
        Container(orders, "Order service", "Kotlin, Spring Boot", "Order API and place-order saga orchestrator")
        ContainerDb(ordersdb, "Orders DB", "PostgreSQL", "Orders, saga state, outbox")
        Container(inventory, "Inventory service", "Kotlin", "Stock levels and reservations")
        ContainerDb(invdb, "Inventory DB", "PostgreSQL", "Stock, reservations, outbox")
        Container(payment, "Payment service", "Java", "Authorisation, capture, void")
        Container(shipping, "Shipping service", "Go", "Shipments and carrier integration")
        Container(notify, "Notification service", "Node.js", "Email and push")
        Container(cdc, "CDC relay", "Debezium on Kafka Connect", "Publishes outbox rows from each DB")
        ContainerQueue(kafka, "Kafka", "Kafka", "Commands and events, keyed by orderId")
    }

    System_Ext(psp, "PSP", "Card payments")
    System_Ext(carrier, "Carrier API", "Parcel labels and tracking")

    Rel(customer, orders, "Places order", "HTTPS")
    Rel(orders, ordersdb, "Order, saga state and outbox in one transaction", "SQL")
    Rel(inventory, invdb, "Reservation and outbox in one transaction", "SQL")
    Rel(cdc, ordersdb, "Reads WAL")
    Rel(cdc, invdb, "Reads WAL")
    Rel(cdc, kafka, "Publishes")
    Rel(orders, kafka, "Consumes replies")
    Rel(inventory, kafka, "Consumes commands")
    Rel(payment, kafka, "Consumes commands, emits events via outbox")
    Rel(shipping, kafka, "Consumes commands, emits events via outbox")
    Rel(notify, kafka, "Consumes order events")
    Rel(payment, psp, "Authorise, capture, void", "HTTPS")
    Rel(shipping, carrier, "Creates labels", "HTTPS")
```

### Place-order saga, including a failure

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer
    participant O as Order service
    participant K as Kafka via outbox
    participant I as Inventory
    participant P as Payment

    C->>O: POST /orders
    Note over O: tx: insert order PENDING, saga RESERVING_STOCK, outbox ReserveStock
    O-->>C: 202 Accepted
    O->>K: ReserveStock (relayed from outbox)
    K->>I: ReserveStock
    Note over I: tx: reserve stock, record message id, outbox StockReserved
    I->>K: StockReserved
    K->>O: StockReserved
    Note over O: tx: saga AUTHORIZING, outbox AuthorizePayment
    O->>K: AuthorizePayment
    K->>P: AuthorizePayment
    P->>K: PaymentDeclined
    K->>O: PaymentDeclined
    Note over O: tx: saga COMPENSATING, outbox ReleaseStock
    O->>K: ReleaseStock
    K->>I: ReleaseStock
    I->>K: StockReleased
    K->>O: StockReleased
    Note over O: tx: order REJECTED, saga done, outbox OrderRejected
    O->>K: OrderRejected
```

On the happy path, `PaymentAuthorized` moves the saga to `CONFIRMED`, emits `OrderConfirmed` and `CreateShipment`, and later `ShipmentDispatched` triggers `CapturePayment`.

## 6. Deep dives

### 6.1 The dual-write problem and the outbox

The tempting implementation is: commit the order to the database, then publish `ReserveStock` to Kafka. If the process crashes between the two, the order exists but nothing ever happens to it. Reversing the order (publish, then commit) is worse: inventory reserves stock for an order that rolled back.

The outbox removes the dual write. The handler inserts the message into the `outbox` table **in the same local transaction** as the state change. Either both commit or neither does. A separate relay then publishes outbox rows to Kafka.

Two relay implementations:

- **Change data capture (my choice).** Debezium reads the PostgreSQL write-ahead log through a logical replication slot and publishes each inserted outbox row; its outbox event router uses `aggregate_id` as the Kafka key and `topic` to route. No polling load on the database, low latency (typically tens of milliseconds), and ordering follows commit order. The cost is running Kafka Connect and watching the replication slot: if the relay stops, PostgreSQL retains WAL and disk usage grows, so slot lag needs an alert.
- **Polling publisher.** A worker selects unpublished rows (`ORDER BY created_at LIMIT 500 FOR UPDATE SKIP LOCKED`), publishes them, and marks or deletes them. Simpler infrastructure, but it adds query load, adds latency equal to the polling interval, and needs care to preserve per-aggregate ordering when several workers run in parallel.

Either way the relay delivers **at least once**: it can crash after publishing and before recording progress, and republish on restart. Consumers must therefore be idempotent. More in [transactional outbox](../patterns/outbox.md).

### 6.2 Idempotent consumers

Kafka consumer groups also redeliver after rebalances or crashes. Each consumer handles a message inside one database transaction that:

1. Inserts `(consumer, message_id)` into `processed_messages`. A primary-key violation means "already handled": skip the business logic, commit, and acknowledge the offset.
2. Applies the business change.
3. Writes any resulting messages to its own outbox.

Offsets are committed to Kafka after the database transaction commits. If the process dies in between, the message is redelivered and step 1 catches it. Kafka's own exactly-once semantics (transactions plus idempotent producers) do not help here, because they cover Kafka-to-Kafka processing, not side effects in an external database. The processed-messages table is the deduplication that actually works end to end. Rows can be pruned after a period comfortably longer than any plausible redelivery, for example 14 days.

Where the business operation is naturally idempotent, use that as well: `ReserveStock` for an order that already has a reservation returns the existing reservation.

### 6.3 Orchestration over choreography

In **choreography**, each service reacts to the others' events: inventory listens for `OrderCreated`, payment listens for `StockReserved`, and so on. No central coordinator, which is attractive for two or three steps. Beyond that, the process exists only implicitly, spread across services; adding a step means changing several of them, cyclic dependencies creep in, and answering "where is order X stuck?" requires correlating events from everywhere.

In **orchestration**, one component owns the process as an explicit state machine and sends commands. I put the orchestrator in the order service, because the saga's state is essentially the order's lifecycle. Participants stay simple: they handle commands and reply with events, knowing nothing about the overall flow. The saga state is persisted in `saga_instances` and advanced in the same transaction as the outbox write that sends the next command, so the orchestrator itself is crash-safe.

The orchestrator is a coupling point, but a deliberate one: the place-order process is a single business capability, and having it in one place makes it testable, versionable and observable. More in [saga](../patterns/saga.md).

### 6.4 Designing the compensations

A saga is a sequence of local transactions where each step that can fail later needs a compensating action. They are not rollbacks; they are new business operations that semantically undo an earlier one and may leave traces (an authorisation that was voided still appears on a bank statement for a while).

| Step | Action | Compensation | Kind |
| --- | --- | --- | --- |
| 1 | Create order `PENDING` | Mark `REJECTED` | compensatable |
| 2 | Reserve stock | Release reservation | compensatable |
| 3 | Authorise payment | Void authorisation (only after a timeout with unknown outcome, or a customer cancellation) | **pivot** |
| 4 | Confirm order, create shipment | none | retriable |
| 5 | Capture payment on dispatch | none (refund is a separate process) | retriable |

The **pivot** is the go/no-go step: if it fails, the saga compensates everything before it; once it succeeds, the remaining steps are retried until they succeed rather than compensated. Voiding the authorisation is not part of normal failure handling; it is used only when the authorisation outcome is unknown after a timeout, or when the customer cancels before dispatch (a separate, explicit business path). That is a business decision, made explicit in the table. Compensations must themselves be idempotent and retriable, because they can fail too; a compensation that keeps failing is retried with backoff and escalates to a human via an alert and a support-tool view, never silently dropped.

### 6.5 The missing "I" and how to live with it

Sagas give atomicity (eventually all or nothing), consistency and durability, but not isolation: other transactions can see intermediate states. Concretely, while an order is `PENDING`, its stock is reserved but not sold. Countermeasures used here:

- **Semantic lock.** `PENDING` status signals "in flight". The cancel endpoint, for example, records the cancellation request on a pending order and the saga applies it at the next step, instead of racing it.
- **Reservations with expiry.** A reservation expires after 15 minutes if never confirmed. That bounds the damage of a stuck saga: stock is never held forever.
- **Commutative updates.** Stock changes are increments and decrements on the stock row, not read-modify-write of absolute values, so the order in which concurrent sagas apply them does not matter.

### 6.6 Timeouts

A participant can be down or a message can sit in a dead-letter queue. Each saga step sets `deadline_at`. A scheduler queries due sagas (`WHERE deadline_at < now() ... FOR UPDATE SKIP LOCKED`) and acts: resend the command (safe, because participants are idempotent) up to a limit, then compensate. Payment authorisation gets 30 seconds before the saga resends and two minutes before it gives up and compensates; a voided authorisation that arrives late is harmless because voiding is idempotent at the PSP.

### 6.7 Poison messages and schema evolution

A message that fails deterministically (bad payload, bug) would block its partition forever, since ordering is per partition. Consumers retry a few times in place with backoff, then park the message on a dead-letter topic with error details and move on. The saga's timeout handles the business consequence. Parked messages are replayed after a fix, which is safe because of idempotency.

Schemas evolve backward-compatibly only: add optional fields, never rename or repurpose. Breaking changes get a new message type, and producers emit both during migration.

## 7. Failure modes

| Failure | Effect | Mitigation |
| --- | --- | --- |
| Order service crashes after commit | None: outbox row is committed | Relay publishes it |
| CDC relay down | Events delayed, not lost; WAL grows | Alert on replication slot lag; relay restarts from its stored offset |
| Duplicate delivery | Risk of double reservation or charge | `processed_messages`, natural idempotency, PSP idempotency keys |
| Participant down | Saga stalls | Deadline scheduler resends, then compensates; order submission unaffected |
| Compensation fails | Inconsistent state (stock held, auth open) | Infinite retry with backoff, alert, support tooling; reservations and authorisations also expire on their own |
| Poison message | Partition blocked | Bounded retries, dead-letter topic, replay after fix |
| Kafka outage | No progress between services | Outbox rows accumulate safely; API keeps accepting orders as `PENDING` |
| Customer cancels during saga | Race between cancel and confirm | Cancellation recorded on the saga, applied at the next transition |

## 8. Trade-offs

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Cross-service consistency | Saga | Distributed transaction (2PC/XA) | Services own their DBs; 2PC couples availability and is poorly supported by Kafka and most cloud databases |
| Coordination | Orchestration in order service | Choreography | Five participants; explicit, observable process |
| Event publishing | Outbox via CDC | Polling publisher; direct publish | No dual write; low latency; no polling load |
| Delivery semantics | At least once plus idempotent consumers | Exactly once | Achievable end to end; Kafka EOS does not cover DB side effects |
| API style | 202 and async status | Synchronous until confirmed | Submission availability independent of downstream services |
| Isolation | Semantic locks, expiring reservations | Global locks | Keeps services decoupled; bounds harm of stuck sagas |

## 9. What I would do differently at 10x scale

At 20 million orders per day (~5,000 orders/s at peak, ~60,000 messages/s):

- **Use a workflow engine for orchestration.** Hand-rolled saga tables work well up to a point. At this scale, with more saga types (returns, exchanges, split shipments), a durable workflow engine such as Temporal or Camunda gives timers, retries, versioning of in-flight workflows and visibility out of the box. The outbox pattern stays for domain events that other teams consume.
- **Partition the order service's database** by order ID, so saga state and outbox rows for one order stay on one shard and the local-transaction guarantee holds per shard. Run one CDC connector per shard.
- **Split topics by domain and criticality.** Keep payment and inventory commands on dedicated topics with their own consumer capacity, so a notification backlog during a campaign never delays payment authorisation.
- **Read models for support and customers.** Build an order-history projection from events (see [CQRS](../patterns/cqrs.md)) instead of querying the transactional order tables for every tracking page view.
- **Inventory hot spots.** A limited-stock item in a flash sale turns its stock row into a contention point. Pre-split the stock into buckets per warehouse or per shard, or move that SKU to a dedicated reservation queue, rather than letting thousands of sagas lock one row.
