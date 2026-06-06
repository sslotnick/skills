<!-- TEMPLATE: Tier 2. Copy to TARGET repo as `docs/agents/architecture.md`.
     Module boundaries, data flow, and patterns. Point at code; don't restate it.
     Delete guidance comments in the generated file. -->

# Architecture

## Module boundaries
<!-- The big pieces and the line between them. What each owns; what it must NOT reach
     across. -->

| Module | Owns | Must not |
|---|---|---|
| `<module>` | <responsibility> | <forbidden dependency/reach> |

## Data flow
<!-- How a request/job moves through the system, end to end. Numbered or arrowed.
     Name the entry point and the source of truth at each hop. -->

1. <entry point> → <next> → <store/source of truth>.

## Patterns to follow
<!-- Conventions that are decisions, not style. "We do X this way, because Z." -->
- <Pattern> — <how, and why>.

## Patterns to avoid
<!-- Things that look reasonable but are wrong here, with the reason. -->
- **Avoid** <anti-pattern> — <because Z; do Y instead>.
