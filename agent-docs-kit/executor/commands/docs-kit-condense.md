---
description: Condense a shipped spec into self-contained ADRs, then delete the spec and its plans (destructive).
argument-hint: <path-to-spec>
---

Run the `condense` verb of the `agent-docs-kit` skill on the spec at: $ARGUMENTS

Follow the `condense` procedure in the `agent-docs-kit` skill (it reads its own
`BOOTSTRAP.md` and `templates/adr.md`). Condensing means the spec has **shipped**: the
working tree should end up carrying neither the implemented spec nor the plan(s) that
planned it.

1. **Read the spec and triage its content into three buckets.** Be opinionated — default
   to *not* writing an ADR; each one must earn its tokens (context economy, per
   `STANDARD.md`).
   - **Load-bearing → ADR.** A durable decision a future agent must respect. It qualifies
     only if **both** hold: (a) *if a future agent did the opposite, that would be a
     regression — not merely a different valid choice*, and (b) *it is non-derivable from
     the code*. These are the **why** behind a road taken, **why alternatives were
     rejected**, cross-cutting **invariants**, constraints that outlive this feature,
     **human-enforced conventions**, and **footguns**.
   - **Task-specific → drop.** Scope, acceptance criteria, step ordering, ticket
     breakdown, rollout/migration steps already executed — anything describing the *work*
     rather than a durable *rule*. Git history is the archive.
   - **Obvious from the code → drop.** Anything an agent learns by reading the source in a
     minute: the schema, the function that does X, config values, file layout. Restating
     it rots into lies the agent will trust over its own reading.

   Present the proposed ADR list (load-bearing items only), one line of reasoning each,
   and confirm **that list** with the user. This is the one judgment call worth a human
   glance — the deletions below are not.
2. For each confirmed decision, draft a self-contained ADR from the skill's
   `templates/adr.md` into `docs/adr/NNNN-*.md` — restate the context so the ADR stands
   alone, and under Provenance record the originating spec path plus any deleted plan
   paths (from step 3).
3. **Find the corresponding plans.** Grep the repo for plan-shaped files that name or link
   to the spec (by path or feature name) — the implementation plan(s) produced when the
   spec was planned. Treat matches as part of the same shipped unit.
4. **Delete and stage together, without asking.** `git rm` the spec and the plans from
   step 3 and `git add` the new ADRs as a single staging action, so the addition and the
   deletions land as one reviewable change. Do **not** prompt before deleting — condensing
   a shipped spec *means* deleting it; that is the point of the verb.
5. **Report what you did.** Print a concise summary — ADRs added, spec deleted, plans
   deleted, all staged. No prompts. The user reviews the staged diff (`git status`) before
   committing.
