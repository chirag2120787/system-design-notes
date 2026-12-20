# C4 diagram starter (Mermaid)

The [C4 model](https://c4model.com/) describes software at four zoom levels: **Context** (the system and its users and neighbours), **Container** (deployable or runnable units and data stores), **Component** (the major building blocks inside one container) and **Code**. In practice the first two levels carry most of the value; draw a component diagram only for a container that is genuinely complex.

Mermaid supports C4 syntax natively (`C4Context`, `C4Container`, `C4Component`). It is still marked experimental, so keep diagrams small and check the rendering on GitHub. If the layout becomes unreadable, a plain `flowchart` with C4-style labels is a perfectly good fallback; one is included at the end.

Conventions I follow:

- Every element gets a name, a technology (for containers and components) and a one-line responsibility.
- Every relationship is labelled with a verb phrase and, where it matters, the protocol.
- One diagram answers one question. If you need a legend to explain it, it is probably too big.

## Level 1: System context

```mermaid
C4Context
    title System context for {System name}

    Person(customer, "Customer", "Uses the product through web or mobile")
    Person(support, "Support agent", "Handles customer cases")

    System(system, "{System name}", "{What the system does, in one line}")

    System_Ext(idp, "Identity provider", "Authenticates users via OIDC")
    System_Ext(email, "Email service", "Sends transactional email")

    Rel(customer, system, "Uses", "HTTPS")
    Rel(support, system, "Looks up customers and orders", "HTTPS")
    Rel(system, idp, "Validates tokens against", "OIDC")
    Rel(system, email, "Sends notifications via", "HTTPS API")
```

## Level 2: Containers

```mermaid
C4Container
    title Container diagram for {System name}

    Person(customer, "Customer", "Uses the product")

    System_Boundary(sys, "{System name}") {
        Container(spa, "Web app", "TypeScript, React", "Delivers the UI in the browser")
        Container(api, "API service", "Kotlin, Spring Boot", "Handles business logic and exposes a REST API")
        Container(worker, "Worker", "Kotlin", "Processes background jobs from the queue")
        ContainerDb(db, "Primary database", "PostgreSQL", "Stores accounts, orders and audit data")
        ContainerQueue(queue, "Message broker", "Kafka", "Carries domain events between services")
    }

    System_Ext(email, "Email service", "Sends transactional email")

    Rel(customer, spa, "Uses", "HTTPS")
    Rel(spa, api, "Calls", "JSON over HTTPS")
    Rel(api, db, "Reads from and writes to", "SQL")
    Rel(api, queue, "Publishes events to")
    Rel(worker, queue, "Consumes events from")
    Rel(worker, email, "Sends email via", "HTTPS")
```

## Level 3: Components (one container)

```mermaid
C4Component
    title Component diagram for the API service

    Container(spa, "Web app", "React", "Delivers the UI")
    ContainerDb(db, "Primary database", "PostgreSQL", "Stores business data")

    Container_Boundary(api, "API service") {
        Component(ctrl, "Order controller", "Spring MVC", "Validates requests and maps them to commands")
        Component(svc, "Order service", "Kotlin", "Applies business rules and coordinates the transaction")
        Component(repo, "Order repository", "Spring Data JDBC", "Persists orders")
        Component(outbox, "Outbox writer", "Kotlin", "Writes events in the same transaction")
    }

    Rel(spa, ctrl, "Calls", "JSON over HTTPS")
    Rel(ctrl, svc, "Invokes")
    Rel(svc, repo, "Uses")
    Rel(svc, outbox, "Uses")
    Rel(repo, db, "Reads and writes", "SQL")
    Rel(outbox, db, "Inserts outbox rows", "SQL")
```

## Fallback: C4-style flowchart

Use this when the native C4 layout fights you. It renders everywhere Mermaid does.

```mermaid
flowchart LR
    customer["Customer<br/>[Person]"]
    subgraph sys["{System name}"]
        api["API service<br/>[Container: Kotlin]<br/>Business logic, REST API"]
        db[("Primary database<br/>[Container: PostgreSQL]")]
        queue[["Message broker<br/>[Container: Kafka]"]]
    end
    email["Email service<br/>[Software System]"]

    customer -->|"Uses (HTTPS)"| api
    api -->|"Reads/writes (SQL)"| db
    api -->|"Publishes events"| queue
    api -->|"Sends email via (HTTPS)"| email
```
