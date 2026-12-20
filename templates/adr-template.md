# ADR-NNNN: {Short title, stated as the decision or the problem}

<!--
MADR-style Architecture Decision Record.
One decision per file. Name the file NNNN-short-title.md and number sequentially.
Never rewrite an accepted ADR: supersede it with a new one and link both ways.
-->

- **Status:** {proposed | accepted | rejected | deprecated | superseded by [ADR-NNNN](NNNN-title.md)}
- **Date:** {YYYY-MM-DD}
- **Deciders:** {names or roles of the people who made the decision}
- **Consulted:** {people or teams whose input was sought}
- **Informed:** {people or teams who are told about the outcome}

## Context and problem statement

{Two to five sentences. What situation forces a decision? What question are we answering? Link the relevant ticket, incident or design doc.}

## Decision drivers

- {Driver 1, e.g. "p99 latency under 50 ms for reads"}
- {Driver 2, e.g. "the team has no operational experience with Kafka"}
- {Driver 3, e.g. "data must stay in the EU"}

## Considered options

1. {Option A}
2. {Option B}
3. {Option C}

## Decision outcome

Chosen option: **{Option X}**, because {one or two sentences tying the choice back to the decision drivers}.

### Consequences

- Good: {what gets easier or better}
- Bad: {what gets harder, what we now have to operate, what we gave up}
- Neutral: {follow-up work, migrations, things to watch}

### Confirmation

{How will we know the decision was implemented and holds up? E.g. a load test result, an architecture fitness function, a review in three months.}

## Pros and cons of the options

### {Option A}

{Short description or link.}

- Good, because {argument}
- Bad, because {argument}

### {Option B}

- Good, because {argument}
- Bad, because {argument}

### {Option C}

- Good, because {argument}
- Bad, because {argument}

## More information

{Links to benchmarks, spikes, related ADRs, vendor docs. Note any conditions under which this decision should be revisited.}
