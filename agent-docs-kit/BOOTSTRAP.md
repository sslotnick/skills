# Bootstrap & Maintenance

How to apply this kit to a target repo, and how to keep the docs from rotting. Every
step here is runnable by a human or an agent — the optional executor (see
`SKILL.md` in this directory) only automates the orchestration of these same steps.

Paths like `templates/AGENTS.md` below are relative to the `agent-docs-kit/` directory.

## Bootstrap (ordered)

1. **Discover.** Read the target repo before writing anything:
   - Detect the stack and the real commands (look at `package.json` scripts, `Makefile`,
     `pyproject.toml`, CI config). Point at lint/format configs rather than restating them.
   - Find entry points (mains, route tables, CLI definitions).
   - Identify bounded contexts (top-level modules / packages).
   - Collect domain terms and any past decisions (existing ADRs, long PR threads, code
     comments that explain *why*).
2. **Draft Tier 0** (`AGENTS.md`) from `templates/AGENTS.md`. **Verify every command in
   the table actually runs.** Keep within the budget (≤ ~200 lines); demote anything
   that doesn't earn its place to a deeper tier.
3. **Draft Tiers 1–2** — `docs/agents/mental-model.md` (with a glossary) and
   `docs/agents/architecture.md` (module map + data flow).
4. **Add depth selectively** — a Tier 3 subsystem doc only for non-trivial bounded
   contexts; Tier 4 ADRs for notable past decisions; Tier 5 playbooks for the top 3–5
   recurring tasks.
5. **Wire adapters** — copy the adapter templates so `CLAUDE.md`,
   `.cursor/rules/agents.mdc`, and `.github/copilot-instructions.md` all point at
   `AGENTS.md`. Never duplicate guidance into them. Prefer pointer files over symlinks
   (symlinks are fragile across tools and OSes).
6. **Self-audit** against `RUBRIC.md`; fix until passing (≥ 12/14, no zeros).

## Maintenance / freshness (treat drift as a bug)

- **Generate volatile sections.** Where possible, generate the command table from
  package scripts so it can't drift.
- **CI checks.** Recommended for the target repo:
  - links/anchors resolve,
  - `AGENTS.md` stays within the size budget,
  - a `last-reviewed` staleness signal on deeper docs.
- **PR discipline.** Changing a subsystem updates its Tier-3 doc (add a PR-template
  checkbox).
- **Spec lifecycle (condense).** When a feature ships, extract the spec's *load-bearing*
  decisions into self-contained ADRs (`templates/adr.md`), then **delete the spec and the
  plan(s) that planned it** from the working tree — staging the ADR additions and the
  deletions together. Git history is the archive; the ADR's Provenance records the paths.
  The working tree carries no implemented specs or plans.

## Manual equivalents of the executor verbs

| Verb | Manual procedure |
|---|---|
| `bootstrap` | Run the ordered Bootstrap steps above. |
| `audit` | Score the docs against `RUBRIC.md`. |
| `update` | Regenerate volatile sections (e.g., the command table) from their sources. |
| `condense <spec>` | Triage the spec (load-bearing → ADR; task-specific & code-obvious → drop), write a self-contained ADR per load-bearing decision from `templates/adr.md`, then `git rm` the spec + its plan(s) and `git add` the ADRs in one staging action. |
