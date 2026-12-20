# System Design Notes

Design write-ups, pattern notes and templates for backend systems. I use them for three things:

1. To keep my own thinking sharp: writing a design down end to end exposes the hand-waving that a whiteboard hides.
2. As material for mentoring engineers preparing for system design interviews, especially for roles in the German tech market.
3. As a place to work out how architecture modeling (C4, ArchiMate) fits into everyday engineering work.

Every design here is written from scratch. The numbers are back-of-envelope estimates, not benchmarks; they exist to show the reasoning, and you should redo them for your own constraints.

## How the notes are structured

| Folder | What is in it |
| --- | --- |
| [`designs/`](designs/) | Long-form system designs (1,500–2,500 words each). Each follows the same outline: requirements, estimates, API, data model, C4 container diagram, sequence diagram, deep dives, failure modes, trade-offs table, and what changes at 10x scale. |
| [`patterns/`](patterns/) | Short notes on recurring patterns: what problem each solves, when to use it, and when not to. The designs link to these instead of re-explaining them. |
| [`templates/`](templates/) | Starting points for your own work: an ADR template (MADR-style), a design doc template, and a C4 starter in Mermaid. |
| [`architecture-modeling/`](architecture-modeling/) | Notes on modeling architecture formally, starting with how ArchiMate and C4 complement each other. |

Diagrams are written in [Mermaid](https://mermaid.js.org/) so they render directly on GitHub and live in version control next to the text.

## Index

### Designs

| # | Design | Core ideas |
| --- | --- | --- |
| 1 | [URL shortener at scale](designs/01-url-shortener.md) | Key generation without coordination, read-heavy caching, 301 vs 302, async click analytics |
| 2 | [Payments ledger with idempotency](designs/02-payments-ledger.md) | Double-entry accounting, idempotency keys, immutable journal, reconciliation with a PSP |
| 3 | [Distributed rate limiter](designs/03-rate-limiter.md) | Token bucket vs sliding window, atomic Redis Lua scripts, fail-open vs fail-closed |
| 4 | [Event-driven order processing](designs/04-order-processing-outbox-saga.md) | Transactional outbox, orchestrated saga, compensations, idempotent consumers |

### Patterns

| Pattern | One-line summary |
| --- | --- |
| [Transactional outbox](patterns/outbox.md) | Write the event in the same DB transaction as the state change, publish it afterwards |
| [Saga](patterns/saga.md) | A long-running business transaction as a sequence of local transactions with compensations |
| [Idempotency keys](patterns/idempotency-keys.md) | Let clients retry unsafe operations without doing the work twice |
| [CQRS](patterns/cqrs.md) | Separate the write model from one or more read models |
| [Circuit breaker](patterns/circuit-breaker.md) | Stop calling a dependency that is failing, and probe it before trusting it again |

### Templates

| Template | Use it for |
| --- | --- |
| [ADR (MADR-style)](templates/adr-template.md) | Recording one architecture decision and its alternatives |
| [Design doc](templates/design-doc-template.md) | Proposing a system or significant change before building it |
| [C4 starter (Mermaid)](templates/c4-starter.md) | Context, container and component diagrams you can copy and edit |

### Architecture modeling

| Note | Summary |
| --- | --- |
| [ArchiMate alongside C4](architecture-modeling/archimate-and-c4.md) | Layers, viewpoints, which notation fits which question, and a worked example |

## How to approach a system design interview

The interview is not a test of whether you know the "right" architecture. It tests whether you can turn an ambiguous problem into a defensible design and explain the trade-offs out loud. A structure that works in a 45–60 minute slot:

**1. Requirements (5–8 min).** Separate functional requirements (what the system does) from non-functional ones (latency, availability, durability, consistency, compliance). Ask who the users are, what the read/write mix is, and what "correct" means. Write the agreed scope down and say what is out of scope. Most weak interviews go wrong here: the candidate designs a different system than the one asked for.

**2. Estimates (3–5 min).** Rough numbers for requests per second (average and peak), storage growth per year, bandwidth, and working-set size for caches. Round aggressively: 1 day ≈ 10^5 seconds is fine. The goal is to find which resource is the bottleneck, not to be precise. State the conclusion: "this is read-heavy at ~40k RPS peak, the dataset fits on one machine, so the hard part is latency, not storage."

**3. API (3–5 min).** Define the main endpoints or messages: method, path, request, response, error cases. Mention idempotency for anything that creates or moves value. This forces precision about what the system actually exposes.

**4. Data model (5 min).** Entities, keys, access patterns, and the store that fits them. Pick the partition key based on the dominant query. Justify relational vs key-value vs log with the access pattern, not with fashion.

**5. High-level design (10 min).** Draw the boxes: clients, edge, services, data stores, queues. Walk one request through the diagram end to end. Keep it simple first; a working design you can extend beats an elaborate one you cannot explain.

**6. Deep dives (10–15 min).** Pick the two or three parts that are genuinely hard for this problem (key generation, consistency of a counter, exactly-once effects) and go deep. Often the interviewer will steer; if not, choose the part tied to the most important non-functional requirement.

**7. Trade-offs and failure modes (5 min).** What happens when each component fails? What did you give up and why? What would you change at 10x scale? Naming the weaknesses of your own design is a strong signal of seniority.

Habits that help: think out loud, check in with the interviewer at each transition, write numbers down, and prefer "it depends on X; given our requirement Y, I choose Z" over absolute statements.

## How I use this for mentoring

Many of the engineers I mentor are moving into the German market from abroad or from adjacent roles. Interview loops here often include a system design round even for mid-level positions, and interviewers tend to value structured reasoning, explicit trade-offs and attention to data correctness and privacy (GDPR comes up more often than people expect).

A typical session: the mentee picks a design from this repo they have *not* read, we run it as a mock interview, and afterwards we compare their design with the write-up. The write-up is not the answer; it is one reasonable answer, and the differences are what we discuss. Mentees then write an ADR for one decision they would make differently, using the template in `templates/`. Writing the decision down is the step that builds the skill.

## License

The content is released under the [MIT License](LICENSE).

Why MIT rather than CC BY 4.0: most of this repository is prose, which CC BY 4.0 is designed for, but a meaningful part is code-like material (Mermaid diagrams, SQL schemas, Lua scripts, templates) that people will paste into their own repositories and design docs. MIT covers both prose and code with one short, familiar license that engineering teams and legal departments already approve routinely, so nobody has to work out which license applies to which snippet. The only obligation is keeping the copyright notice.
