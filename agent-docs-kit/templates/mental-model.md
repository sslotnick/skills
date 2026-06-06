<!-- TEMPLATE: Tier 1. Copy to TARGET repo as `docs/agents/mental-model.md`.
     Capture the NON-DERIVABLE domain model — the thing a new agent can't infer from
     reading a few files. Delete guidance comments in the generated file. -->

# Mental model

## What the system is
<2–4 sentences: the problem the system solves and how it thinks about that problem.
Not the architecture — the *concept*.>

## Core entities
<!-- The nouns the domain is built from. Name → one-line meaning → where it lives. -->

| Entity | Meaning | Lives in |
|---|---|---|
| `<Entity>` | <one line> | `<path or module>` |

## Glossary (domain term → code concept)
<!-- The highest-value section. Map the words humans say to the symbols in the code.
     This is what lets an agent translate a request into the right files. -->

| Domain term | Code concept |
|---|---|
| <"a booking"> | `<Reservation model / reservations table>` |

## Key lifecycles / state machines
<!-- For each important entity that changes state: the states and the transitions.
     Plain prose or a small diagram. This is rarely obvious from code. -->

- **<Entity>:** `<state A>` → `<state B>` (on `<event>`) → `<state C>`. Invariant:
  <what must always hold>.
