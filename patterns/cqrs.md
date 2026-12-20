# CQRS (Command Query Responsibility Segregation)

## Problem

One data model is asked to serve two very different jobs: enforcing business rules on writes, and answering many differently shaped queries fast. Normalised write models need joins for every screen; denormalising them for reads makes writes complicated and invariants harder to enforce.

## Solution

Separate the **write model** (commands, validated against invariants, usually normalised) from one or more **read models** (projections shaped for specific queries). Changes to the write side are propagated to read models, typically through events.

```mermaid
flowchart LR
    C["Client"] -->|"commands"| W["Write model<br/>(rules, invariants)"]
    W --> WDB[("Write store")]
    WDB -->|"events / CDC"| P["Projector"]
    P --> RDB[("Read store<br/>e.g. Elasticsearch, Redis, denormalised SQL")]
    C -->|"queries"| RDB
```

CQRS is a spectrum:

1. Separate query and command classes over the same database (cheap, often enough).
2. Read-optimised views or replicas in the same database technology.
3. Separate read stores fed asynchronously by events.

Only level 3 brings eventual consistency, and with it the main cost: a user may not see their own write immediately. Handle that explicitly: return the new state from the command, read from the write model for the author for a short time, or wait on a version number.

CQRS is often paired with event sourcing, but neither requires the other.

## When to use

- Read and write workloads differ sharply in shape or scale (many queries per write, search, aggregations, dashboards).
- Several consumers need different views of the same data (customer order history, support timeline, finance report).
- The write side has rich invariants you want to keep isolated from query concerns.

## When not to use

- CRUD applications where reads mirror writes. You get two models and a sync pipeline for no gain.
- When users must always see strongly consistent results and you cannot design around the lag.
- Small teams without the operational capacity to run, monitor and rebuild projections. Projections need replay tooling; without it, a projection bug means corrupted read data with no clean recovery.

Used in: [order processing at 10x scale](../designs/04-order-processing-outbox-saga.md#9-what-i-would-do-differently-at-10x-scale).
