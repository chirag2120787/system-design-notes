# Using ArchiMate alongside C4

C4 and ArchiMate are often presented as competitors. They answer different questions, for different audiences, at different scopes. This note explains what each is for, how their concepts map, and when I reach for which, using the order processing system from [design 4](../designs/04-order-processing-outbox-saga.md) as a worked example.

## The short version

- **C4** describes the structure of *one software system* for the people who build and run it. It has few concepts, is easy to learn in an afternoon, and is deliberately notation-light.
- **ArchiMate** is an enterprise architecture modeling language (an Open Group standard, currently version 3.2). It describes how *business, applications and technology* relate across an organisation, including why things exist (motivation) and how they change over time (implementation and migration).

If your question is "how is this system built and deployed?", use C4. If your question is "which business processes depend on this application, what runs it, which goals does it serve, and what breaks if we replace it?", use ArchiMate.

## ArchiMate essentials

### Layers

ArchiMate organises the core of the language in three layers, with further layers and an aspect around them:

| Layer | Describes | Example elements |
| --- | --- | --- |
| Strategy | What the organisation intends to be able to do | Capability, Value stream, Resource, Course of action |
| Business | How the organisation works | Business actor, Business role, Business process, Business service, Business object |
| Application | Software supporting the business | Application component, Application service, Application interface, Data object |
| Technology | Infrastructure that runs the software | Node, Device, System software, Technology service, Artifact, Communication network |
| Physical | Physical equipment and facilities | Equipment, Facility, Distribution network, Material |
| Implementation and migration | Change over time | Work package, Deliverable, Plateau, Gap |
| Motivation (aspect) | Why | Stakeholder, Driver, Goal, Outcome, Principle, Requirement, Constraint |

### Aspects within a layer

Each core layer distinguishes **active structure** (who or what does something: actor, component, node), **behaviour** (what is done: process, function, service) and **passive structure** (what is acted on: business object, data object, artifact). The same pattern repeats in every layer, which is what makes cross-layer analysis possible.

### Relationships

A fixed set with defined semantics: composition, aggregation, assignment, realization, serving, access, influence, triggering, flow, specialization and association. The two most useful for connecting layers are **realization** (a component realises a service) and **serving** (a service serves a process or another component). These carry meaning a tool can reason about, unlike C4's free-text arrow labels.

### Viewpoints

A model can contain thousands of elements; nobody should see them all at once. A **viewpoint** defines which elements and relationships are shown for a particular stakeholder concern. ArchiMate 3.x ships example viewpoints, including:

| Viewpoint | Shows | Typical audience |
| --- | --- | --- |
| Layered | All layers stacked, for one scope | Architects, steering meetings |
| Application cooperation | Application components and the flows between them | Solution architects, integration teams |
| Application usage | Which business processes use which applications | Business owners, process managers |
| Technology usage | Which applications run on which infrastructure | Operations, platform teams |
| Implementation and deployment | Artifacts deployed on nodes | Operations, security |
| Capability map | Business capabilities, often heat-mapped | Executives, portfolio management |
| Goal realization / Motivation | Goals, requirements and what realises them | Management, compliance |
| Migration | Plateaus and the gaps between them | Programme managers |

## Concept mapping

The mapping is not exact, but close enough to keep both models consistent:

| C4 | ArchiMate | Notes |
| --- | --- | --- |
| Person | Business actor or Business role | ArchiMate separates the actor (Customer) from the role it plays |
| Software system | Application component (top level), or a grouping | Systems you do not own are still application components, just outside your scope |
| Container (service, app) | Application component, realised by an Artifact deployed on a Node or System software | ArchiMate splits "logical component" from "what is deployed where" |
| Container (database) | Data object accessed by an application component, plus System software (e.g. PostgreSQL) | C4 treats the database as a box; ArchiMate distinguishes the data from the engine |
| Component | Nested Application component | Rarely modelled in ArchiMate; most EA models stop at C4 container level |
| Relationship ("calls", "publishes to") | Flow, serving, triggering or access | Pick the relationship by meaning, not by arrow direction |
| Deployment diagram | Technology usage or Implementation and deployment viewpoint | |
| (no equivalent) | Business process, Capability, Goal, Requirement, Work package | This is what ArchiMate adds |

## When each fits

**Use C4 when:**

- The audience is a delivery team, new joiners, or reviewers of a design document.
- The scope is one system and its immediate neighbours.
- Diagrams should live in the repository and change with the code (Mermaid, PlantUML, Structurizr DSL).
- Speed matters more than formal consistency.

**Use ArchiMate when:**

- You need to connect IT to business: which processes, capabilities or products depend on a system.
- You need impact analysis across many systems: "if we decommission the legacy ERP, which processes and interfaces are affected?"
- You plan change over time: baseline, target and transition architectures (plateaus) with the work packages between them.
- Governance requires a consistent enterprise model. In Germany, enterprise architecture repositories are common in banks, insurers and the public sector, and ArchiMate is the usual notation there.

**Use both when** a solution architect works between an enterprise architecture function and delivery teams. A pattern that works well: the ArchiMate model holds the application components, their business context and their technology mapping at container level; each team's repository holds C4 diagrams for its own system, with the system and container names matching the ArchiMate element names exactly. Then the two models can be cross-referenced, and drift is easy to spot in review.

## Worked example: order placement

Scope: how the "place order" business process is supported by the services in design 4, and what they run on.

### The C4 view (for the team)

Already in [design 4](../designs/04-order-processing-outbox-saga.md#5-high-level-design): containers, databases, Kafka, and labelled interactions. It answers "how do I build and change this?" It says nothing about which business capability this serves, who owns the process, or why the outbox was introduced.

### The ArchiMate view (layered viewpoint)

Elements:

| Layer | Element type | Name |
| --- | --- | --- |
| Motivation | Driver | Customers abandon purchases when orders fail silently |
| Motivation | Goal | Every accepted order reaches a definitive outcome |
| Motivation | Requirement | No accepted order is lost; no duplicate charges |
| Strategy | Capability | Order management |
| Business | Business actor | Customer |
| Business | Business process | Place order |
| Business | Business service | Online ordering |
| Business | Business object | Order |
| Application | Application service | Order submission service |
| Application | Application component | Order service |
| Application | Application component | Inventory service |
| Application | Application component | Payment service |
| Application | Data object | Order record |
| Technology | Node | Kubernetes cluster (EU region) |
| Technology | System software | PostgreSQL |
| Technology | System software | Kafka |
| Technology | Artifact | order-service container image |

Key relationships:

- Customer *is assigned to* Place order. Place order *realizes* Online ordering. Order management capability *is realized by* Place order.
- Order submission service *serves* Place order. Order service *realizes* Order submission service.
- Order service *flows to* Inventory service and Payment service (commands and events via Kafka).
- Order service *accesses* (writes) Order record. Order record *realizes* the business object Order.
- order-service container image *realizes* Order service and *is assigned to* (deployed on) the Kubernetes cluster. PostgreSQL and Kafka *serve* the Order service.
- Order service *realizes* the requirement "No accepted order is lost", which *realizes* the goal, which is *influenced by* the driver.

Mermaid has no ArchiMate notation, so the diagram below uses a flowchart with one subgraph per layer and the ArchiMate relationship names on the edges. In a real repository you would model this in a proper tool and export the view.

```mermaid
flowchart TB
    subgraph M["Motivation"]
        drv["Driver<br/>Orders fail silently"]
        goal["Goal<br/>Every order reaches an outcome"]
        req["Requirement<br/>No lost orders, no double charges"]
    end
    subgraph S["Strategy"]
        cap["Capability<br/>Order management"]
    end
    subgraph B["Business"]
        cust["Business actor<br/>Customer"]
        proc["Business process<br/>Place order"]
        bsvc["Business service<br/>Online ordering"]
    end
    subgraph A["Application"]
        asvc["Application service<br/>Order submission"]
        ord["Application component<br/>Order service"]
        inv["Application component<br/>Inventory service"]
        pay["Application component<br/>Payment service"]
        rec["Data object<br/>Order record"]
    end
    subgraph T["Technology"]
        img["Artifact<br/>order-service image"]
        k8s["Node<br/>Kubernetes cluster EU"]
        pg["System software<br/>PostgreSQL"]
        kafka["System software<br/>Kafka"]
    end

    drv -->|influences| goal
    req -->|realizes| goal
    cust -->|assigned to| proc
    proc -->|realizes| bsvc
    proc -->|realizes| cap
    asvc -->|serves| proc
    ord -->|realizes| asvc
    ord -->|realizes| req
    ord -->|flow| inv
    ord -->|flow| pay
    ord -->|access| rec
    img -->|realizes| ord
    img -->|assigned to| k8s
    pg -->|serves| ord
    kafka -->|serves| ord
```

### What the ArchiMate view lets you answer

- **Impact:** if Kafka is unavailable, which business processes degrade? Follow the serving and realization relationships upwards: Order service, then Order submission, then Place order, then the Order management capability.
- **Traceability:** why does the order service have an outbox and idempotent consumers? Because it realises the requirement "no lost orders", which traces to a goal and a driver. That link is where an [ADR](../templates/adr-template.md) belongs.
- **Change planning:** replacing the payment service with a new PSP integration becomes a work package in a migration view, with the baseline and target plateaus showing exactly which flows change.

None of these are questions C4 is designed to answer, and none of them help a developer wire up a Kafka consumer. That is the point: the two notations cover different concerns, and the mapping table keeps them aligned.

## Practical advice

- **Start with C4.** Most teams get more value from a correct container diagram than from any enterprise model. Add ArchiMate when the questions above come up.
- **Model only what someone will look at.** For each ArchiMate view, name the stakeholder and the question it answers. Unused elements are maintenance cost.
- **Keep models in version control.** Structurizr DSL for C4, and Archi (the open-source ArchiMate tool) with its coArchi Git collaboration plugin, both work with ordinary pull requests. The Open Group exchange format lets you move ArchiMate models between tools.
- **Share names, not diagrams.** Keeping element names identical across C4 and ArchiMate does more for consistency than trying to generate one from the other.
- **Do not force ArchiMate into team-level design reviews.** Its precision is valuable at enterprise scope and is overhead at the level of a single service.
