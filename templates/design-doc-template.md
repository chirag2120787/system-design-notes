# Design: {System or change name}

| | |
| --- | --- |
| **Author(s)** | {names} |
| **Reviewers** | {names} |
| **Status** | {draft \| in review \| approved \| implemented \| abandoned} |
| **Last updated** | {YYYY-MM-DD} |
| **Related** | {tickets, ADRs, previous designs} |

<!--
Aim for a document a reviewer can read in 20 minutes.
Write the summary last. Delete sections that genuinely do not apply, but say why in one line.
-->

## 1. Summary

{Three to five sentences: what you propose to build, why, and the one or two key decisions a reviewer must agree with.}

## 2. Context and problem

{What exists today, what is wrong with it, and who is affected. Include data: error rates, latency, cost, support tickets.}

## 3. Goals and non-goals

**Goals**

- {Measurable goal, e.g. "checkout p99 below 300 ms at 2x current peak"}

**Non-goals**

- {Things a reader might assume are in scope but are not}

## 4. Requirements

### Functional

- {What the system must do}

### Non-functional

| Quality | Target | Notes |
| --- | --- | --- |
| Availability | {e.g. 99.9% monthly} | |
| Latency | {e.g. p99 < 100 ms} | |
| Durability | {e.g. no acknowledged write lost} | |
| Consistency | {e.g. read-your-writes for the author} | |
| Compliance | {e.g. GDPR, data residency EU} | |

## 5. Estimates

{Traffic (average and peak), storage growth, bandwidth, cache working set. Show the arithmetic so reviewers can check it.}

## 6. Proposed design

### 6.1 Architecture overview

{C4 container diagram. Start from `templates/c4-starter.md`.}

### 6.2 API

{Endpoints or message contracts: request, response, errors, idempotency, versioning.}

### 6.3 Data model

{Entities, keys, indexes, partitioning, retention.}

### 6.4 Key flows

{Sequence diagrams for the two or three most important flows, including one failure path.}

## 7. Alternatives considered

| Option | Why not |
| --- | --- |
| {Alternative} | {Reason, tied to a requirement} |

## 8. Failure modes and operations

- **Dependencies and what happens when each fails:** {…}
- **Monitoring and alerting:** {SLIs, dashboards, alerts}
- **Capacity and scaling:** {…}
- **Runbook links:** {…}

## 9. Security and privacy

{AuthN/AuthZ, secrets, personal data handled, retention and deletion, threat model highlights.}

## 10. Rollout plan

{Feature flags, migration steps, backfill, dual writes, rollback procedure, success criteria for each stage.}

## 11. Open questions

- {Question, owner, due date}
