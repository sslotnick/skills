# Agent Docs Standard

How to document a codebase so an LLM coding agent can understand it and operate
effectively. This is the standard the rest of the kit implements.

## The governing constraint: context economy

Documentation for an LLM agent obeys one constraint human docs lack: **every token
of docs competes with code, the conversation, and the agent's own reasoning.** Docs
are not free reference material the reader can ignore — they are loaded into a finite
window and displace other signal. A doc that does not earn its tokens is a net
negative, not a neutral.

## Three principles

1. **Document what the code can't tell you.** Agents read code well; restating it is
   waste, and it rots into lies the agent will trust over its own reading. High-value
   content is the *non-derivable*: the **why**, cross-cutting **invariants**, the
   **domain / mental model**, **human-enforced conventions**, and **footguns**.
2. **Optimize for navigation over exposition.** The highest-leverage artifact is a
   reliable **map**: "to do X, the entry point is Y, the source of truth is Z." A
   trustworthy index saves more tokens than any prose.
3. **Progressive disclosure, not one big file.** A thin always-loaded entrypoint plus
   depth pulled on demand. One mega-file fails both ways: complete enough to be useful
   is too big to always load; small enough to always load is incomplete.

## The tier model

Documentation is split into tiers by how often an agent needs it. Only Tier 0 is
always loaded; everything else is reached through Tier 0's router.

| Tier | What it holds | Lands at | Loaded |
|---|---|---|---|
| 0 Entrypoint | Commands, repo map, hard rules, router | repo root `AGENTS.md` | **always** |
| 1 Mental model | Domain model, glossary, lifecycles | `docs/agents/mental-model.md` | on demand |
| 2 Architecture | Module boundaries, data flow, patterns | `docs/agents/architecture.md` | on demand |
| 3 Subsystem | One bounded context, deep | `docs/agents/subsystems/<name>.md` | on demand |
| 4 Decisions | One ADR per durable decision | `docs/adr/NNNN-*.md` | on demand |
| 5 Playbooks | Numbered recipe per recurring task | `docs/agents/playbooks/<task>.md` | on demand |

## Content rules

- **Document the non-derivable.** Why, invariants, domain model, human-enforced
  conventions, footguns. If the agent could learn it by reading the code in a minute,
  don't write it down.
- **Never restate code.** No restating of function bodies, type definitions, or config
  values that live in the source. Point at them instead.
- **Point, don't copy.** Use `file:line` references and "source of truth is X" pointers.
  A pointer that resolves is worth more than a paragraph that drifts.
- **Stable over volatile.** Prefer facts that change rarely. Where a volatile fact must
  appear (e.g., the command table), generate it from its source (e.g., package scripts)
  rather than hand-maintaining it.
- **Imperative guardrails with reasons.** Rules read "**Never** X — do Y, because Z." A
  rule without its *because* gets argued away by the next agent.
- **Annotate every pointer with when to follow it.** Router links say "read this
  when…" so the agent spends tokens only when relevant.

## Anti-patterns

- **The mega-file.** One giant doc that is either too big to always load or too thin to
  be complete. Use tiers.
- **Duplication across tool files.** Copying guidance into `CLAUDE.md`, cursor rules,
  and copilot instructions guarantees drift. Keep one source of truth (`AGENTS.md`) and
  make every other file a thin pointer.
- **Restated code.** Prose that paraphrases the source. It rots; the agent trusts it
  over the code; net negative.
- **Stale specs and plans in the working tree.** A shipped feature's design spec — and
  the implementation plan(s) that planned it — left in place are forward-looking documents
  describing a past plan: confusing and token-costly. Extract the spec's durable decisions
  into ADRs and delete the spec *and* its plans (git history is the archive).
- **Unannotated routers.** A list of links with no "read this when…" forces the agent
  to open files to find out whether they matter.
