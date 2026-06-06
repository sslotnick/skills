<!--
  TEMPLATE: Tier 0 entrypoint. Copy to the TARGET repo root as `AGENTS.md`.
  BUDGET: target ≤ ~200 lines for the generated file. Anything that doesn't earn its
  place here gets demoted to a deeper tier (see the router in "Deeper docs").
  Sections are ordered by access frequency — most-reached-for first.
  Delete every <!-- guidance --> comment from the generated file.
-->

# <Project name> — agent guide

<!-- 1. WHAT THIS IS — 1–3 sentences: product + domain + stack. No history, no sales. -->
<One to three sentences: what the product is, the domain it operates in, the stack.>

## Commands

<!-- 2. COMMANDS — exact, copy-pasteable. Prefer generating this table from package
     scripts / Makefile so it can't drift. Every command here MUST actually run. -->

| Task | Command |
|---|---|
| Install | `<exact command>` |
| Build | `<exact command>` |
| Test | `<exact command>` |
| Run (dev) | `<exact command>` |
| Lint | `<exact command>` |
| Typecheck | `<exact command>` |

## Setup

<!-- 3. SETUP — first-time-only steps. If long, replace with a one-line pointer:
     "See docs/agents/setup.md". Keep the common path here. -->
<First-time setup steps, or a one-line pointer.>

## Repo map

<!-- 4. REPO MAP — directories + purpose, plus task routing. This is the highest-value
     section: "to do X → look in Y; source of truth is Z." Keep to top-level + the few
     directories an agent actually navigates. -->

| Path | Purpose |
|---|---|
| `<dir>/` | <what lives here> |

**Routing:**
- To <do X> → look in `<path>`; source of truth is `<path/file>`.

## Hard rules

<!-- 5. HARD RULES — ~5–12 imperative guardrails. Format each as:
     "**Never** X — do Y, because Z." A rule with no reason gets argued away. -->

- **Never** <do X> — <do Y instead>, because <Z>.

## Conventions

<!-- 6. CONVENTIONS — naming/style/key patterns the code can't tell you. Point at the
     lint/format config rather than restating it. If rich, link to Tier 2 and keep this
     to a pointer. -->
- <Convention> — <or: "See docs/agents/architecture.md for patterns.">

## Deeper docs

<!-- 7. ROUTER to Tiers 1–5. Every link annotated with WHEN to read it. Omit tiers that
     don't exist yet. This is how progressive disclosure works — keep depth out of this
     file and behind these links. -->

- [`docs/agents/mental-model.md`](docs/agents/mental-model.md) — read when you need the
  domain model, glossary, or core lifecycles.
- [`docs/agents/architecture.md`](docs/agents/architecture.md) — read when you need
  module boundaries, data flow, or patterns to follow.
- [`docs/agents/subsystems/`](docs/agents/subsystems/) — read when working deep in one
  bounded context.
- [`docs/adr/`](docs/adr/) — read when you need the **why** behind a decision before
  changing it. Never undo an ADR'd decision without reading its ADR.
- [`docs/agents/playbooks/`](docs/agents/playbooks/) — read when doing a recurring task
  (e.g., "add a DB field", "add a route").

## Gotchas

<!-- 8. GOTCHAS — footguns and surprising behavior that will bite an agent. Each one
     line: the surprise + what to do. -->
- <Surprising behavior> — <what to do about it>.
