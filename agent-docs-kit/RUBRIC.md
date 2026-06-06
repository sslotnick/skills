# Agent Docs Rubric

A scored self-audit. Each of the seven dimensions scores **0, 1, or 2**. An agent or a
human can run this against a target repo's docs. Max score 14; aim for ≥ 12 with no 0s.

For each dimension: **0** = absent/false, **1** = partial, **2** = fully met.

## 1. Context economy
- **2** — `AGENTS.md` is within budget (≤ ~200 lines) **and** progressive disclosure is
  used (depth lives in Tiers 1–5, not crammed into Tier 0).
- **1** — Entrypoint slightly over budget, or some depth that belongs in a lower tier is
  still in Tier 0.
- **0** — One mega-file, or an entrypoint far over budget.

## 2. Navigability
- **2** — A repo map is present, accurate, and includes "to do X → look in Y" routing;
  every pointer/link resolves.
- **1** — Map present but incomplete or partly stale; a few dead pointers.
- **0** — No map, or pointers broadly don't resolve.

## 3. Signal density
- **2** — No restated code, no filler. Content is the non-derivable (why, invariants,
  domain, conventions, footguns).
- **1** — Mostly non-derivable, but some paragraphs paraphrase code.
- **0** — Largely restates what the code already says.

## 4. Verifiability
- **2** — Claims are checkable; source-of-truth is cited; `file:line` refs are valid.
- **1** — Some claims unsourced or some refs stale.
- **0** — Claims are unverifiable or refs are broadly wrong.

## 5. Actionability
- **2** — Guardrails are imperative **and** reasoned ("Never X — do Y, because Z"); at
  least 3 playbooks exist for recurring tasks.
- **1** — Guardrails present but missing reasons, or fewer than 3 playbooks.
- **0** — No actionable guardrails or playbooks.

## 6. Domain clarity
- **2** — A glossary maps domain terms → code concepts; key lifecycles/state machines
  are captured.
- **1** — Glossary or lifecycles present but thin.
- **0** — Neither present.

## 7. Freshness
- **2** — A staleness mechanism exists (generated volatile sections, CI checks, or a
  last-reviewed convention) **and** stable-over-volatile is respected.
- **1** — Some freshness mechanism, inconsistently applied.
- **0** — No mechanism; volatile facts hand-maintained with no guard.

## Scoring
Total `/14`. Any dimension at **0** is a blocker — fix it before claiming the docs pass,
regardless of total.
