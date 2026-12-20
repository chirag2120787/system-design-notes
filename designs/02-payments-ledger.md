# Payments and ledger service with idempotency and double-entry accounting

Most systems tolerate the occasional duplicate or lost write. A payments system does not: charging a customer twice, or paying a merchant money that was never collected, is a real loss and often a regulatory issue. This design covers a payments service for a marketplace (customers pay, the platform keeps a fee, merchants are paid out) and the ledger underneath it. The two ideas that carry the design are **double-entry accounting** as the data model and **idempotency** at every boundary.

## 1. Requirements

### Functional

- Accept a payment from a customer through an external payment service provider (PSP): authorise, then capture.
- Split each captured payment: merchant share and platform fee.
- Support full and partial refunds.
- Show balances per account (merchant payable, platform revenue, PSP receivable) and the entries behind them.
- Reconcile daily against the PSP's settlement reports.
- Pay out merchant balances on a schedule (payout execution itself is a separate service; the ledger records it).

### Non-functional

| Quality | Target |
| --- | --- |
| Correctness | No money created or destroyed: every transaction balances. No duplicate charges on retry. |
| Durability | An acknowledged payment is never lost (RPO = 0). |
| Auditability | Entries are immutable. Every balance is explainable from entries. Retention of up to 10 years (German commercial and tax law: HGB §257, AO §147). |
| Latency | Payment API p99 < 1 s, dominated by the PSP call. Ledger write p99 < 50 ms. |
| Availability | 99.95% for payment acceptance. |
| Consistency | Strong within the ledger. Balances read after a write reflect it. |

Out of scope: card data handling (the PSP tokenises cards, so we stay out of most PCI DSS scope), FX conversion, tax calculation.

## 2. Back-of-envelope estimates

Assume a mid-sized marketplace processing 10 million payments per day.

- **Payments:** 10M / 86,400 ≈ 115/s average. Retail traffic is peaky (evenings, sales events): plan for **~1,000 payments/s** peak.
- **Ledger transactions per payment:** roughly two over the lifecycle (capture, later settlement), plus refunds and payouts. Call it 2.5.
- **Entries per transaction:** 2–4. Say 3. That gives 115 × 2.5 × 3 ≈ 860 entries/s average, **~7,500 entry inserts/s** at peak.
- **Entry size:** ~200 B with indexes. 860/s × 86,400 × 200 B ≈ **15 GB/day**, ~5.5 TB/year, 55 TB for 10 years.
- **API traffic:** reads (balance and history) are perhaps 5x writes, mostly from dashboards. Cacheable for seconds, except where a caller explicitly needs the latest balance.

Conclusion: the write rate fits on one well-provisioned PostgreSQL primary with synchronous replication. Retention volume means old entries move to cheaper partitions or archive storage. The hard problems are correctness under retries and failures, not throughput.

## 3. Double-entry in one paragraph

Every movement of money is a **transaction** made of two or more **entries**. Each entry debits or credits one account. For every transaction, total debits equal total credits, per currency. A balance is the sum of an account's entries. Because every transaction sums to zero, the sum of all balances in the ledger is always zero, which gives you a global invariant you can check at any time. Mistakes are never fixed by editing an entry; they are fixed by posting a new, reversing transaction.

I store entries as signed integers in minor units (cents): **debit is positive, credit is negative**. Then "a transaction balances" becomes `SUM(amount) = 0`. Never use floating point for money.

### Worked example

A customer pays €100.00. The platform fee is 10%. The PSP charges €2.90 and settles two days later.

On capture:

| Account | Type | Debit | Credit |
| --- | --- | ---: | ---: |
| `psp_receivable:psp-a` | asset | 100.00 | |
| `merchant_payable:m_123` | liability | | 90.00 |
| `platform_revenue:fees` | revenue | | 10.00 |

On settlement (the PSP pays out to our bank):

| Account | Type | Debit | Credit |
| --- | --- | ---: | ---: |
| `bank:main-eur` | asset | 97.10 | |
| `psp_fees` | expense | 2.90 | |
| `psp_receivable:psp-a` | asset | | 100.00 |

After both, the PSP receivable is back to zero, the bank holds €97.10, we owe the merchant €90.00, and we earned €10.00 minus €2.90 in costs. Every number is traceable to an entry.

## 4. API

```http
POST /v1/payments
Idempotency-Key: 0b8e4c52-3d1f-4f7e-9a10-2f6c8e1d7a44
Content-Type: application/json

{ "orderId": "ord_789", "merchantId": "m_123", "amount": 10000, "currency": "EUR",
  "paymentMethodToken": "pm_tok_abc", "capture": "automatic" }

201 Created
{ "paymentId": "pay_01J...", "status": "captured", "amount": 10000, "currency": "EUR" }
```

```http
POST /v1/payments/{paymentId}/refunds
Idempotency-Key: 7d2f...
{ "amount": 2500, "reason": "item_returned" }

GET  /v1/accounts/{accountId}/balance          -> { "balance": -9000, "currency": "EUR", "asOfEntryId": 98123311 }
GET  /v1/accounts/{accountId}/entries?cursor=...
```

Rules:

- Every mutating endpoint **requires** `Idempotency-Key`. A request without one is rejected with `400`.
- Same key, same body: return the stored response. Same key, different body: `422`. Same key while the first request is still running: `409` with `Retry-After`.
- Amounts are integers in minor units, always with an explicit currency.
- Status values are a closed set: `pending`, `requires_action`, `authorized`, `captured`, `failed`, `unknown`, `refunded`, `partially_refunded`.

## 5. Data model

```sql
CREATE TABLE accounts (
    id            TEXT PRIMARY KEY,                -- e.g. 'merchant_payable:m_123'
    type          TEXT NOT NULL CHECK (type IN ('asset','liability','revenue','expense','equity')),
    currency      CHAR(3) NOT NULL,
    enforce_normal_balance BOOLEAN NOT NULL DEFAULT FALSE, -- balance may not cross zero against its normal side
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ledger_transactions (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    external_ref  TEXT NOT NULL,                   -- e.g. 'capture:pay_01J...'
    kind          TEXT NOT NULL,                   -- capture | refund | settlement | payout | reversal
    effective_at  TIMESTAMPTZ NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (external_ref)                          -- a business event is booked at most once
);

CREATE TABLE ledger_entries (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    transaction_id  BIGINT NOT NULL REFERENCES ledger_transactions(id),
    account_id      TEXT   NOT NULL REFERENCES accounts(id),
    amount          BIGINT NOT NULL CHECK (amount <> 0), -- debit > 0, credit < 0, minor units
    currency        CHAR(3) NOT NULL
);
CREATE INDEX ON ledger_entries (account_id, id);

CREATE TABLE account_balances (
    account_id     TEXT PRIMARY KEY REFERENCES accounts(id),
    balance        BIGINT NOT NULL,
    last_entry_id  BIGINT NOT NULL
);

CREATE TABLE payments (
    id               TEXT PRIMARY KEY,
    order_id         TEXT NOT NULL,
    merchant_id      TEXT NOT NULL,
    amount           BIGINT NOT NULL,
    currency         CHAR(3) NOT NULL,
    status           TEXT NOT NULL,
    psp_reference    TEXT,
    psp_idempotency  TEXT NOT NULL UNIQUE,         -- key we send to the PSP
    version          INT NOT NULL DEFAULT 0,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE idempotency_keys (
    client_id      TEXT NOT NULL,
    key            TEXT NOT NULL,
    request_hash   BYTEA NOT NULL,
    status         TEXT NOT NULL,                  -- in_progress | completed
    response_code  INT,
    response_body  JSONB,
    locked_until   TIMESTAMPTZ,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (client_id, key)
);
```

Notes:

- **Balanced transactions** are enforced in the posting function, which inserts all entries of a transaction in one database transaction and checks `SUM(amount) = 0` per currency before commit. As a second line of defence, a deferred constraint trigger re-checks at commit time, and a nightly job verifies that all balances still sum to zero.
- **Immutability** is enforced by database permissions: the application role has `INSERT` and `SELECT` on entries and transactions, but no `UPDATE` or `DELETE`.
- `UNIQUE (external_ref)` makes the ledger itself idempotent: posting "capture of pay_01J" twice fails on the second attempt, regardless of what the layers above did.
- Entries are range-partitioned by `id` (or by month), so old partitions can be detached and archived.

## 6. High-level design

```mermaid
C4Container
    title Payments and ledger - container view

    Person(customer, "Customer", "Pays for an order")
    System_Ext(checkout, "Checkout service", "Creates orders and requests payment")

    System_Boundary(p, "Payments platform") {
        Container(payapi, "Payments API", "Java, Spring Boot", "Payment state machine, idempotency, PSP integration")
        Container(ledger, "Ledger service", "Java", "Posts balanced transactions, serves balances")
        Container(recon, "Reconciliation job", "Java batch", "Matches PSP settlement reports against the ledger")
        Container(relay, "Outbox relay", "Debezium", "Publishes committed events")
        ContainerDb(db, "Payments DB", "PostgreSQL, sync replica", "Payments, idempotency keys, ledger, outbox")
        ContainerQueue(bus, "Event bus", "Kafka", "payment.captured, payment.refunded")
    }

    System_Ext(psp, "PSP", "Authorises and captures card payments")

    Rel(customer, checkout, "Checks out", "HTTPS")
    Rel(checkout, payapi, "POST /payments with Idempotency-Key", "HTTPS")
    Rel(payapi, psp, "Authorise and capture with PSP idempotency key", "HTTPS")
    Rel(psp, payapi, "Webhooks", "HTTPS")
    Rel(payapi, ledger, "Post transaction", "in-process or gRPC")
    Rel(ledger, db, "Writes entries", "SQL")
    Rel(payapi, db, "Reads and writes payments", "SQL")
    Rel(relay, db, "Tails outbox via WAL")
    Rel(relay, bus, "Publishes")
    Rel(recon, psp, "Downloads settlement reports", "SFTP or API")
    Rel(recon, ledger, "Posts settlements and flags mismatches")
```

I keep the payments state and the ledger in the **same PostgreSQL database** at this scale. That lets a payment's status change, its ledger entries, the idempotency record and the outbox event commit atomically in one local transaction, which removes a whole class of distributed-consistency problems. The ledger is still a separate module with its own API and its own schema, so it can be split out later.

### Payment flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Checkout
    participant P as Payments API
    participant D as PostgreSQL
    participant S as PSP

    C->>P: POST /payments (Idempotency-Key K)
    P->>D: INSERT idempotency_keys (K, hash, in_progress)
    alt key exists and completed
        D-->>P: conflict
        P-->>C: stored response
    else new key
        P->>D: INSERT payment (status pending, psp_idempotency P1)
        P->>S: authorize and capture (Idempotency-Key P1)
        alt PSP success
            S-->>P: captured, psp_reference
            Note over P,D: one DB transaction
            P->>D: UPDATE payment status captured
            P->>D: INSERT ledger transaction and entries
            P->>D: INSERT outbox payment.captured
            P->>D: UPDATE idempotency_keys completed with response
            P-->>C: 201 captured
        else PSP timeout or 5xx
            P->>D: UPDATE payment status unknown
            P-->>C: 202 pending, poll or wait for webhook
        end
    end
```

## 7. Deep dives

### 7.1 Idempotency at three boundaries

Retries happen everywhere: browsers resubmit, load balancers retry, clients time out and try again. Each boundary needs its own defence.

**Client to Payments API.** The `idempotency_keys` row is inserted first, inside its own short transaction, with status `in_progress` and a `locked_until` lease. The primary key `(client_id, key)` guarantees only one request wins. A concurrent duplicate gets `409`. A retry after completion gets the stored response, byte for byte. If a request crashes mid-way, the lease expires and a retry can resume: the handler looks at the payment row it created earlier (found via `psp_idempotency`) and continues from that state rather than starting over. Keys are kept for at least the client's maximum retry window, typically 24 hours to 7 days, then purged. Details in [idempotency keys](../patterns/idempotency-keys.md).

**Payments API to PSP.** We send our own stable key (`psp_idempotency`, generated once and stored on the payment) with every PSP call. Most major PSPs support idempotency keys on create and capture calls. A retry after a timeout therefore returns the original result instead of charging twice.

**Ledger.** `UNIQUE (external_ref)` on ledger transactions. Even if a bug upstream calls "post capture" twice, the second insert fails and the ledger stays correct.

Defence in depth matters here because each layer has failure modes the others cover.

### 7.2 The unknown outcome

A timeout from the PSP does not mean failure. The charge may have succeeded. The worst possible reaction is to mark the payment failed and let the customer try again with a fresh key: that is how double charges happen.

Instead the payment moves to `unknown`. Three mechanisms resolve it:

1. The PSP's webhook usually arrives within seconds and carries the final status.
2. A resolver job queries the PSP by our idempotency key or reference for every payment that has been `unknown` for more than a minute, with backoff.
3. Daily reconciliation catches anything still unresolved.

The caller receives `202` and either polls or listens for `payment.captured`/`payment.failed`. The UI tells the customer the payment is being confirmed, rather than inviting a second attempt.

### 7.3 Payment state machine

Status transitions are explicit and enforced in code with an optimistic lock (`UPDATE ... WHERE id = ? AND version = ?`):

```text
pending -> requires_action -> authorized -> captured -> (partially_)refunded
pending -> authorized | captured | failed | unknown
unknown -> captured | failed
```

Webhooks can arrive out of order or more than once. A webhook that would move the state backwards (for example `authorized` arriving after `captured`) is acknowledged and ignored. Every webhook is stored raw before processing, so it can be replayed.

### 7.4 Balances and hot accounts

Deriving a balance with `SUM(amount)` over millions of entries is too slow for the API. The posting function updates `account_balances` in the same transaction as the entries:

```sql
UPDATE account_balances
   SET balance = balance + $delta, last_entry_id = $entry_id
 WHERE account_id = $account
RETURNING balance;
```

For accounts with `enforce_normal_balance`, the update carries the bound in its `WHERE` clause. A merchant payable is a liability, so under our sign convention its balance is negative (we owe the merchant). A payout debits it, and must not push it above zero, so the statement adds `AND balance + $delta <= 0`; for a debit-normal account the condition is `>= 0`. If no row is updated, the posting aborts. That is atomic and needs no separate `SELECT ... FOR UPDATE`.

The problem is **hot accounts**. Every capture credits `platform_revenue:fees` and debits `psp_receivable`. At 1,000 payments/s, every transaction contends for the same two balance rows, and row-level locks serialise them. Options:

- **Sub-accounts.** Split the hot account into N shards (`platform_revenue:fees:00` … `:15`), pick one at random per posting, and sum them for reporting. Contention drops by N.
- **Deferred balance for system accounts.** System accounts do not need a real-time balance for every posting; compute theirs asynchronously from entries every few seconds. Customer-facing and limit-checked accounts keep synchronous balances.

I use sub-accounts for platform accounts and synchronous balances for merchants, whose contention is naturally low.

### 7.5 Reconciliation

The ledger records what we believe happened; the PSP's settlement report records what it believes happened. The reconciliation job imports the daily report and matches line by line on PSP reference:

- Matched with equal amounts: post the settlement transaction (as in the worked example).
- In the PSP report but not in our ledger: usually a payment stuck in `unknown`. Resolve it and post.
- In our ledger but not in the report: either timing (it will settle tomorrow) or a real discrepancy. Flag after a grace period.
- Amount mismatch: always a human-reviewed exception.

Exceptions go into a queue with an owner and an SLA. Reconciliation is not optional polish; it is how the system proves it is correct.

### 7.6 Events

Other services (order fulfilment, notifications, merchant dashboards) need to know about payments. Publishing to Kafka directly after commit risks losing the event if the process dies between the two steps. The handler writes an outbox row in the same transaction, and Debezium publishes it from the write-ahead log. See the [transactional outbox](../patterns/outbox.md).

## 8. Failure modes

| Failure | Effect | Mitigation |
| --- | --- | --- |
| PSP timeout | Outcome unknown | `unknown` state, resolver job, webhooks, reconciliation. Never fail blindly. |
| PSP outage | Cannot accept payments | Circuit breaker; route to a secondary PSP where contracts allow; clear error to checkout |
| Duplicate client request | Risk of double charge | Idempotency key table, PSP idempotency key, unique `external_ref` |
| DB primary failure | Writes stop | Synchronous replica in another AZ (RPO = 0), automated failover; idempotency makes client retries safe after failover |
| Duplicate or out-of-order webhooks | Wrong state | Store raw, process idempotently, state machine rejects backwards transitions |
| Bug posts an unbalanced transaction | Money created or lost | Posting check, deferred trigger, nightly zero-sum verification with paging alert |
| Wrong entry posted | Incorrect balance | Reversal transaction referencing the original, never an update |

## 9. Trade-offs

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Storage | One PostgreSQL with sync replica | Distributed SQL (CockroachDB, Spanner) | Local transactions across payments, ledger and outbox; well understood; enough headroom |
| Amount representation | BIGINT minor units, signed | DECIMAL, or separate debit and credit columns | Exact, fast, `SUM = 0` invariant is trivial to check |
| Balance maintenance | Synchronous for user accounts, sharded for system accounts | Always computed from entries | Fast reads and atomic limit checks without global contention |
| Unknown PSP outcome | Explicit `unknown` state | Treat timeout as failure | Avoids double charges |
| Corrections | Reversing entries | Updating entries | Audit trail and legal retention requirements |
| Event publishing | Outbox via CDC | Publish after commit | No lost or phantom events |

## 10. What I would do differently at 10x scale

At 100 million payments per day (~10,000/s peak, ~75,000 entries/s):

- **Shard the ledger by account owner.** Most transactions touch one merchant plus a few system accounts. Shard on merchant ID and give each shard its own sharded set of system sub-accounts, so a typical capture stays a single-shard transaction. Cross-shard movements (rare: transfers between merchants) go through a clearing account and two single-shard transactions linked by a saga, with reconciliation verifying the clearing account nets to zero.
- **Or adopt a purpose-built ledger database.** Systems like TigerBeetle are designed for exactly this workload (high-contention double-entry with strict serialisability). At this scale, evaluating one is cheaper than building the equivalent on a general-purpose database.
- **Separate the ledger from payment orchestration** as independent services with their own databases, connected by the outbox. Atomicity between payment status and ledger posting is then replaced by idempotent posting plus reconciliation between the two.
- **Multiple PSPs as standard**, with routing by cost, authorisation rate and availability, which turns PSP reconciliation into a first-class subsystem.
- **Tiered storage for entries:** hot partitions in the database for the current quarter, then compressed columnar archive (Parquet in object storage, in an EU region) for the remainder of the retention period, still queryable for audits.
