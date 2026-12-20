# Saga

## Problem

A business transaction spans several services, each with its own database. A distributed transaction (two-phase commit) would couple their availability, hold locks across network calls, and is unsupported by most brokers and many cloud databases.

## Solution

Model the business transaction as a **sequence of local transactions**. Each step commits in one service and triggers the next. If a step fails, previously completed steps are undone by **compensating transactions**: new operations that semantically reverse earlier ones (release a reservation, void an authorisation, issue a refund).

Two coordination styles:

| | Choreography | Orchestration |
| --- | --- | --- |
| How | Services react to each other's events | A coordinator sends commands and tracks state |
| Strength | No central component; loose coupling for short flows | Process is explicit, testable, observable |
| Weakness | Flow is implicit; hard to change and debug beyond 3–4 steps | Coordinator is a coupling point and must be crash-safe |

Design rules:

- Classify each step: **compensatable** (can be undone), **pivot** (the go/no-go point), or **retriable** (after the pivot; must eventually succeed).
- Compensations must be idempotent and retriable. Plan for a compensation that keeps failing: alert and hand over to a human.
- Sagas lack isolation. Others can observe intermediate states. Use semantic locks (a `PENDING` status), expiring reservations, and commutative updates.
- Persist saga state and send the next command atomically, which in practice means using the [outbox](outbox.md).
- Every step needs a timeout, with a defined action when it fires.

## When to use

- Multi-service business processes that must end consistently: order placement, booking travel, onboarding with external checks.
- When each participant already owns its data and you want to keep it that way.

## When not to use

- When all the data lives in one database. Use a local ACID transaction; a saga is strictly more complex.
- When you need strict isolation, for example two operations that must never observe each other's partial state. Reconsider service boundaries instead.
- When a step cannot be compensated and cannot be made the pivot or retriable (sending a physical letter in step 2 of 5). Reorder the steps so irreversible actions come last.
- For long-running flows with many timers, branches and versions. A workflow engine (Temporal, Camunda) is the better tool; it implements the saga for you.

Used in: [order processing](../designs/04-order-processing-outbox-saga.md).
