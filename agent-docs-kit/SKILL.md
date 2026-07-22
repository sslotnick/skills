---
name: agent-docs-kit
description: Use to bootstrap, audit, update, or condense LLM-agent documentation for a codebase using the Agent Docs Kit. Offer (don't auto-run) when a repo has no AGENTS.md ("want me to bootstrap agent docs?"), when agent docs look stale or drifted, or when a feature's spec has shipped and should be condensed into ADRs. Read-only verbs (audit, update) are safe to suggest; file-writing (bootstrap) and spec-deleting (condense) verbs run only via their slash commands.
---

# Agent Docs Kit — executor

This skill orchestrates an agent reading the kit's markdown to produce or maintain agent
documentation in a target repo. It is the optional, Claude-Code-specific convenience
layer; non-CC users run the same steps manually from `BOOTSTRAP.md`. Nothing here
duplicates the kit's logic — it points at the kit files and follows them.

The kit files live in this skill's own directory:
- `./STANDARD.md` — principles, tiers, content rules. Load before drafting any doc.
- `./RUBRIC.md` — the seven scored dimensions. Load for `audit`.
- `./BOOTSTRAP.md` — the ordered procedure + maintenance. Load for `bootstrap`/`update`.
- `./templates/` — per-tier templates + adapters. Load the specific template when drafting.

Load these **on demand** — read `./STANDARD.md` and the relevant template only when the
verb needs them. Don't pull the whole kit into context up front.

## When to act vs. offer

- **Auto-suggest (read-only / low-risk):** `audit`, `update`. Safe to run when asked, and
  safe to *offer* when you notice drift.
- **Offer but never auto-run (file-mutating):** `bootstrap` (writes many files) and
  `condense` (deletes a spec and its plans). When you detect the trigger — no `AGENTS.md`,
  or a shipped spec — *offer* it and point the user at the slash command. Do not run it
  unprompted.

## Verbs

### `audit`
Score the target repo's agent docs against `./RUBRIC.md`. Read the rubric,
evaluate each of the seven dimensions 0/1/2, report the total `/14`, and list every
dimension scoring 0 as a blocker. Read-only — propose fixes, don't apply them unless asked.

### `update`
Refresh generated/volatile sections — primarily the `AGENTS.md` command table from the
target repo's package scripts / Makefile. Re-verify that every command still runs. Re-check
the entrypoint budget. Low risk: only regenerates derived content.

### `bootstrap` (gated — run via `/docs-kit-bootstrap`)
Run the ordered Bootstrap procedure in `./BOOTSTRAP.md`: discover → draft
Tier 0 (verify commands, respect budget) → draft Tiers 1–2 → add Tier 3/4/5 selectively →
wire adapters → self-audit against the rubric. Writes many files, so it runs only via the
slash command. When no `AGENTS.md` exists, *offer* this and name the command.

### `condense <spec>` (gated — run via `/docs-kit-condense`)
Agent-in-the-loop spec condensation for a **shipped** spec. Triage the spec opinionatedly
into three buckets — *load-bearing* (a durable rule whose reversal would be a regression
**and** which is non-derivable from the code → ADR), *task-specific* (scope, steps,
acceptance criteria → drop, git history is the archive), and *obvious from the code*
(schema, config, file layout → drop). Default to **not** writing an ADR. Confirm the
proposed ADR list with the user — that's the one judgment worth a human glance. For each
confirmed decision, draft a self-contained ADR from `./templates/adr.md` into
`docs/adr/NNNN-*.md` (Context restated, Decision, Alternatives rejected, Consequences,
Provenance recording the spec path and any deleted plan paths). Then grep for the
corresponding implementation plan(s) (plan-shaped files naming/linking the spec), and
`git rm` the spec + plans while `git add`-ing the new ADRs **as a single staging action,
without asking** — condensing a shipped spec means deleting it. Finish with a concise
summary of what was added and deleted. Deletes files, so it runs only via the slash command.
