---
description: Bootstrap LLM-agent documentation for this repo using the Agent Docs Kit (writes many files).
---

Run the `bootstrap` verb of the `agent-docs-kit` skill against the current repository.

Follow the ordered Bootstrap procedure in the skill's `BOOTSTRAP.md`, reading its
`STANDARD.md` and the relevant `templates/` files on demand (the skill resolves these
from its own directory). This writes `AGENTS.md`, files under `docs/agents/` and
`docs/adr/`, and the adapter files. Before writing, confirm the plan with the user;
verify every command in the Tier 0 table actually runs; keep `AGENTS.md` within budget;
finish by self-auditing against the skill's `RUBRIC.md`.
