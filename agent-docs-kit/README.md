# Agent Docs Kit

A reusable, vendor-neutral kit for documenting any codebase so that LLM coding agents can
understand it and operate effectively. It ships **once** and is **applied** to many target
repos. It is not documentation for this repo — it is the standard, templates, rubric, and
process for producing such documentation anywhere.

The kit is governed by one idea — **context economy**: every token of docs competes with
code, the conversation, and the agent's reasoning. So: document what the code can't tell
you, optimize for navigation over exposition, and use progressive disclosure (a thin
always-loaded `AGENTS.md` + depth on demand).

## 60-second quickstart

1. Read [`STANDARD.md`](STANDARD.md) — the principles and the tier model.
2. Follow [`BOOTSTRAP.md`](BOOTSTRAP.md) — discover the repo, then draft docs from
   `templates/`, starting with the keystone [`templates/AGENTS.md`](templates/AGENTS.md).
3. Wire the [`templates/adapters/`](templates/adapters/) so `CLAUDE.md`, Cursor, and
   Copilot all point at `AGENTS.md` (single source of truth — never duplicate).
4. Self-audit against [`RUBRIC.md`](RUBRIC.md); fix until passing (≥ 12/14, no zeros).

Claude Code users can automate steps 1–4 with the optional executor —
this directory doubles as the `agent-docs-kit` skill (see [`SKILL.md`](SKILL.md)), with
slash commands in [`executor/commands/`](executor/commands/). Everyone else uses the
manual procedures in `BOOTSTRAP.md`; the kit is fully usable without the executor.

## What's in here

| File | What it is |
|---|---|
| [`STANDARD.md`](STANDARD.md) | Principles, tier model, content rules, anti-patterns. |
| [`RUBRIC.md`](RUBRIC.md) | Seven scored (0/1/2) quality dimensions; self-audit. |
| [`BOOTSTRAP.md`](BOOTSTRAP.md) | Apply-to-a-repo procedure + maintenance/freshness. |
| [`templates/`](templates/) | Per-tier templates (Tier 0–5) + tool adapters. |
| [`SKILL.md`](SKILL.md) | Optional Claude Code executor skill (this dir is the skill). |
| [`executor/commands/`](executor/commands/) | Optional Claude Code slash commands. |

## The tiers

| Tier | Template | Lands in a target repo at | Loaded |
|---|---|---|---|
| 0 Entrypoint | `templates/AGENTS.md` | `AGENTS.md` | **always** |
| 1 Mental model | `templates/mental-model.md` | `docs/agents/mental-model.md` | on demand |
| 2 Architecture | `templates/architecture.md` | `docs/agents/architecture.md` | on demand |
| 3 Subsystem | `templates/subsystem.md` | `docs/agents/subsystems/<name>.md` | on demand |
| 4 Decisions | `templates/adr.md` | `docs/adr/NNNN-*.md` | on demand |
| 5 Playbooks | `templates/playbook.md` | `docs/agents/playbooks/<task>.md` | on demand |
