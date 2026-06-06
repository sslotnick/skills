---
description: Condense a shipped spec into self-contained ADRs, then delete the spec (destructive).
argument-hint: <path-to-spec>
---

Run the `condense` verb of the `agent-docs-kit` skill on the spec at: $ARGUMENTS

Follow the `condense` procedure in the `agent-docs-kit` skill (it reads its own
`BOOTSTRAP.md` and `templates/adr.md`):

1. Read the spec. Propose which decisions in it are **load-bearing** (durable decisions a
   future agent must respect), and confirm the list with the user. Do not decide this
   unilaterally.
2. For each confirmed decision, draft a self-contained ADR from the skill's
   `templates/adr.md` into `docs/adr/NNNN-*.md` — restate the context so the
   ADR stands alone, and record the originating spec path under Provenance.
3. **Delete the spec** from the working tree (git history is the archive). Confirm the
   deletion with the user first — this is destructive.
