<!-- TEMPLATE: Tier 4. Copy to TARGET repo as `docs/adr/NNNN-short-title.md` where NNNN
     is the next zero-padded number. Keep to ≤ 1 page. MUST be self-contained: an agent
     reads ONLY this file to understand and respect the decision — never require opening
     a spec. Delete guidance comments in the generated file. -->

# ADR NNNN: <short decision title>

- **Status:** Accepted <!-- Accepted | Superseded by ADR NNNN | Deprecated -->
- **Date:** <YYYY-MM-DD>

## Context
<!-- The forces at play. Enough that the decision makes sense on its own — restate the
     relevant constraints; do not point at a spec for them. -->
<What situation forced a decision? What constraints mattered?>

## Decision
<!-- The decision, stated as a present-tense rule the agent must respect. -->
We <decision>.

## Alternatives rejected
<!-- The roads not taken and WHY. This is the guardrail: it tells a future agent the
     cost of undoing the decision. -->
- **<Alternative>** — rejected because <reason / cost>.

## Consequences
<!-- What this commits us to — good and bad. -->
- <Consequence>.

## Provenance
<!-- The originating spec and its implementation plan(s) are DELETED from the working tree;
     git history is the archive. Record the paths so the long-form is recoverable. No live
     links — they won't resolve. Omit the plan line if there was no plan. -->
Originating spec: `<path/to/spec-file.md>` (deleted after condensing;
recover with `git log --all -- <that path>`).
Implementation plan(s): `<path/to/plan-file.md>` (deleted after condensing).
