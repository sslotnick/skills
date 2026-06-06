---
name: linear-issue-drift
description: >
  Analyzes whether a Linear issue's description still reflects what the code actually does.
  Use this skill whenever the user wants to check if a Linear issue is still valid, has drifted
  from the implementation, needs updating, or should be closed. Also handles: batch review of
  multiple issues at once, reviewing a parent issue alongside all its sub-issues (children), and
  generating a summary report across an entire set of issues. Trigger phrases include: "check
  this issue", "is this issue still valid", "does this issue match the code", "review my Linear
  ticket", "has this drifted", "is this still relevant", "check all sub-issues", "batch review
  these issues", "audit our backlog", or any time the user pastes one or more Linear issue IDs
  or URLs alongside a request to audit or verify them against the codebase.
compatibility:
  tools:
    - Linear MCP (for fetching issue details)
    - Bash (for reading files, running grep/ripgrep, git log)
---

# Linear Issue Drift Checker

This skill compares Linear issue descriptions, acceptance criteria, and comments against the
current codebase to determine if issues are still valid, have been partially or fully addressed,
or have drifted in scope or intent.

Supports three modes:
- **Single issue** — deep analysis of one issue
- **Parent + sub-issues** — analyze a parent and all its children as a unit
- **Batch** — review a list of issues and produce a summary report

---

## Mode Detection

Determine which mode to use before starting:

| What the user provides | Mode |
|---|---|
| One issue ID / URL | Single issue |
| One issue ID + "and its sub-issues" / "children" | Parent + sub-issues |
| Multiple issue IDs, a label, or "audit the backlog" | Batch |

If unclear, ask: *"Do you want me to analyze just this one issue, or also pull in its sub-issues?"*

For batch mode, also ask: *"Should I analyse all issues at once, or focus on a specific state
(e.g. In Progress, Todo)?"*

---

## Phase 1: Fetch Issues

### Single issue
Fetch by ID or URL. Extract: title, description, state, priority, labels, comments, parent,
children (sub-issue IDs), assignee, team.

### Parent + sub-issues mode
1. Fetch the parent issue (same fields as above).
2. Extract all child issue IDs from `.children.nodes`.
3. Fetch each child issue individually.
4. Note the relationship — sub-issues often inherit context from the parent that isn't repeated
   in their own description.

### Batch mode
1. If the user provided a list of IDs, fetch each one.
2. If they described a set (e.g. "all In Progress issues for the API team"), use
   `linear_list_issues` with appropriate filters, then fetch details for each result.
3. Cap at **20 issues per batch** unless the user explicitly asks for more. If over the cap,
   warn and ask which subset to prioritize, or offer to do it in rounds.

See `references/linear-mcp-tools.md` for fetch/filter syntax.

---

## Phase 2: Understand Intent

For each issue, before touching the codebase, form a clear model of what it claims:

1. **What problem does it describe?** (1–2 sentences)
2. **What solution or change does it propose?** (specific behaviors, APIs, UI changes, logic)
3. **What acceptance criteria exist?** (explicit or implied)
4. **Any red flags in the issue itself?** (contradictions, vague scope, outdated tech references)

In parent + sub-issues mode:
- Read the parent first to build a high-level mental model.
- Then read each sub-issue in context of the parent — a sub-issue that looks vague alone may
  make sense once you understand the parent's scope.
- Note sub-issues that seem to duplicate each other or contradict the parent.

In batch mode:
- Do this step per-issue but keep it brief — a sentence or two per issue is enough at this stage.
- Look for patterns across the set (e.g. "6 of 10 issues reference the old auth system").

---

## Phase 3: Investigate the Codebase

Search for evidence related to each issue. Batch your searches where possible — if multiple
issues mention the same module or keyword, one search covers all of them.

```bash
# Broad keyword search
rg -l "keyword" --type ts   # or js, py, go, etc.

# Search for specific function/class names mentioned in the issue
rg "functionName|ClassName" -n

# Check git history for related changes
git log --oneline --all --grep="keyword" -20

# Check recent changes to relevant files
git log --oneline -20 -- path/to/relevant/file.ts

# Look for TODOs or comments referencing issue IDs
rg "ENG-123|ENG-124|ENG-125" -i -n

# Find all issue ID references in one pass
rg "ENG-\d+" -o -n | sort | uniq -c | sort -rn
```

Adjust search strategy by issue type:
- **Bug fix** → look for the buggy code path and whether it's been patched
- **Feature** → look for implementation or stubs/TODOs
- **Refactor** → compare old pattern described vs. what exists now
- **Documentation** → check if docs/comments have been updated

In parent + sub-issues mode:
- Start with the parent's keywords to orient yourself in the codebase.
- Then narrow to each sub-issue's specific scope.
- Note which sub-issues share code paths — they may need to be resolved together.

Don't just grep — open and read relevant file sections. Use `git show` or `git diff` to inspect
actual changes.

---

## Phase 4: Drift Analysis

For each issue, classify drift across three dimensions:

### Implementation Status
- **Not started** — no evidence anything has been done
- **Partially implemented** — some parts done, others not
- **Fully implemented** — the described work appears complete
- **Implemented differently** — done, but not how the issue specified
- **Superseded** — a different approach was taken that makes this obsolete

### Description Accuracy
- **Still accurate** — description matches current reality
- **Partially stale** — some details outdated, core still valid
- **Mostly stale** — codebase has moved on significantly
- **Entirely invalid** — no longer applies

### Scope Drift
- **Scope unchanged**
- **Scope narrowed** — only a subset is still relevant
- **Scope expanded** — real problem is larger than captured
- **Scope changed** — problem is real but framing is wrong

In parent + sub-issues mode, also assess:
- **Sub-issue coverage** — does the set of sub-issues fully cover the parent's scope?
- **Orphaned sub-issues** — sub-issues that no longer connect to the parent's current goals
- **Missing sub-issues** — work implied by the parent that has no sub-issue
- **Sub-issue contradictions** — two sub-issues that conflict with each other or the parent

---

## Phase 5: Present Findings

### Single issue report

```
## Issue Drift Report: [ID] — [Title]

**Current State**: [Linear status]
**Drift Verdict**: [e.g. "Partially implemented, description mostly stale"]

### What the issue says
[1–3 sentence summary]

### What the code shows
[Specific findings — cite files/functions/commits]

### Key discrepancies
- [Mismatch #1]
- [Mismatch #2]

### Confidence
[High / Medium / Low — and why]
```

### Parent + sub-issues report

```
## Issue Drift Report: [Parent ID] — [Title]
> Parent issue analysis + [N] sub-issues

**Parent Status**: [Linear status]
**Overall Verdict**: [e.g. "Parent mostly stale; 3/5 sub-issues implemented, 1 orphaned"]

### Parent Issue
[What it says vs. what the code shows — 3–5 sentences]

### Sub-issue Summary

| ID | Title | Status | Implementation | Description | Action Needed |
|----|-------|--------|----------------|-------------|---------------|
| ENG-101 | ... | In Progress | Fully implemented | Mostly stale | Close / update |
| ENG-102 | ... | Todo | Not started | Still accurate | No change |
| ENG-103 | ... | Todo | Superseded | Entirely invalid | Close |

### Cross-cutting Findings
- [e.g. "ENG-101 and ENG-102 touch the same file — coordinate resolution"]
- [e.g. "No sub-issue covers the auth piece mentioned in the parent"]
- [e.g. "ENG-103 conflicts with the approach taken in ENG-101"]

### Per-issue Details
[Expand each sub-issue with the single-issue format if warranted, or keep brief if clear]
```

### Batch report

```
## Batch Drift Report — [N] Issues

**Summary**
- ✅ Still valid, no action needed: [N]
- ⚠️  Description needs update: [N]
- 🔴 Should be closed / obsolete: [N]
- ❓ Unclear — needs human review: [N]

### Issue Breakdown

| ID | Title | Verdict | Confidence | Recommended Action |
|----|-------|---------|------------|-------------------|
| ENG-101 | ... | Fully impl, stale desc | High | Update + close |
| ENG-102 | ... | Not started, still valid | High | No change |
| ENG-103 | ... | Superseded | Medium | Close with note |
| ...     | ... | ...                    | ...  | ...           |

### Patterns & Themes
[Cross-cutting observations — e.g. "5 issues reference the v1 API which was removed in March",
"Most drift is in the auth module", "Several issues were split into sub-issues but parents
weren't updated"]

### Issues Needing Human Eyes
[List any where confidence is Low or findings were contradictory]
```

---

## Phase 6: Ask What to Do Next

After presenting findings, offer concrete next steps. In batch/parent mode, ask at two levels:

**Level 1 — Overall strategy:**
> I've reviewed [N] issues. Would you like to:
> - [ ] Go through each one and decide individually?
> - [ ] Apply bulk actions (e.g. close all "fully implemented" issues at once)?
> - [ ] Focus on a specific subset first (e.g. just the ones marked 🔴)?
> - [ ] Export this report as a comment on the parent issue?

**Level 2 — Per-issue actions** (after user picks strategy):

For each issue (or group), offer the appropriate options:

- **Fully implemented / stale** → Close with comment? Update description? Leave as-is?
- **Partially implemented** → Update to reflect remaining work? Create sub-issues for gaps?
  Add a status comment?
- **Stale description, work still needed** → Rewrite description? Add clarifying comment?
- **Invalid / obsolete** → Close with explanation? Convert to docs issue?
- **Parent + orphaned sub-issues** → Close orphans? Unlink from parent?
- **Parent missing coverage** → Create new sub-issues for the gaps?

In batch mode, support bulk decisions: *"Close all the 🔴 ones with a standard message"* should
be doable in one confirmation step, not N individual confirmations.

---

## Phase 7: Execute

If the user asks you to take action, use the Linear MCP. Always show what you're about to write
before submitting.

### Description rewrites
- Preserve original intent
- Add separator + note: *"Updated [date] to reflect implementation as of [commit/branch]."*
- Move substantially different original to `## Original Description` section below

### Closing comments template
```
Closing this issue. After reviewing the codebase:

[1–2 sentences on findings]

[If implemented: "The described behavior is present in [file/function]."]
[If superseded: "This was addressed differently via [approach]."]
[If invalid: "This no longer applies because [reason]."]
```

### Bulk close (batch mode)
If the user approves closing multiple issues:
1. Show the full list with their proposed closing comments before doing anything.
2. Ask for one confirmation: *"Ready to close these [N] issues. Proceed?"*
3. Execute sequentially, reporting progress as you go.
4. If any fail, report which ones and why without stopping the rest.

### Parent issue update (parent mode)
After resolving sub-issues, offer to update the parent:
- Rewrite description to reflect current state of the sub-issues
- Add a rollup comment summarizing what was done to each child
- Update parent state if all sub-issues are now resolved

---

## Tips & Edge Cases

- **Issue has no description**: Work from title and comments. Flag this explicitly.
- **Monorepo / large codebase**: Ask which package or service is most relevant before broad search.
- **No git access**: Fall back to file search only; note the limitation.
- **Conflicting signals**: If comments say "done" but code doesn't show it, surface both.
- **Issue links to a PR**: Check if merged and what it changed.
- **Very old issues**: Check if referenced code patterns still exist.
- **Sub-issues with no description**: Treat the parent as the source of truth for intent.
- **Circular sub-issues**: Linear can have multi-level hierarchies — only go one level deep unless
  the user asks for deeper traversal.
- **Batch over cap**: If >20 issues, do the highest-priority ones first and offer to continue.
- **Parent already closed**: Still check sub-issues — they may be open and orphaned.

---

## Reference Files

- `references/linear-mcp-tools.md` — Available Linear MCP operations and parameters, including
  filtering by state/label/team and child issue fetching
