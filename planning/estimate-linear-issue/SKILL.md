---
name: estimate-linear-issue
description: Estimate the size (XS-XL) of a Linear issue using a calibrated rubric with 5 risk dimensions and anchor examples. Use when the user invokes /estimate, asks to size a ticket, asks "what's the t-shirt for", or pastes a Linear ID/URL with an estimation request. Reads the issue via Linear MCP, reads relevant repo context, scores risks, and offers to write the estimate back to Linear.
---

# Estimate Linear Issue

## Purpose

Produce a calibrated, explainable t-shirt size estimate (XS-XL) for a Linear issue. The size represents the total time a senior developer using Claude Code and an automated GitHub code review agent would spend taking the issue from "starting" through PR merge.

## Size scale

| Size | Hour band |
|------|-----------|
| XS | < 2h |
| S | 2-4h |
| M | 4-8h |
| L | 8-16h |
| XL | > 16h |

Time is **start to PR merge**: reading the ticket, discovery, implementing with the agent, self-review, addressing automated review feedback, human review iterations, and merging. Time excludes long async waits (waiting on another person/team, waiting on external systems) — call those out separately, not folded into the size. Assumes a senior developer using Claude Code and an automated code-review agent.

## When to invoke

User says any of:
- `/estimate YS-XXXX`
- `/estimate <linear-url>`
- "estimate this ticket", "size this", "what's the t-shirt for"
- Pastes a Linear issue with an explicit estimation ask

## Inputs required

A Linear issue ID or URL. If the user provides only a description without an ID, ask them to either create a Linear ticket first or paste the ID. The skill needs Linear MCP access for full context.

## Workflow

Execute these 7 steps in order. Do not skip steps.

### Step 1: Fetch the issue via Linear MCP

Use `mcp__claude_ai_Linear__get_issue` (or the appropriate Linear MCP tool available in the session) to retrieve:
- Title, description, labels, status
- Comments (for context the description may lack)
- Parent issue (if any) and sub-issues
- Attached docs or links

If Linear MCP is unavailable or the issue cannot be fetched, tell the user explicitly and ask whether to proceed using just the title/description they can provide.

### Step 2: Read repo context

From the working directory, identify which areas of the codebase the ticket likely touches. Use:
- Domain words in the title/description (e.g., "budget", "approval", "draw export") to locate directories
- File or component names mentioned in the ticket
- `git log` to skim recent PRs that touched the same area for precedent

Open 1-5 of the most-relevant files briefly. The goal is enough context to score Territory and Cross-cutting dimensions accurately. Do not read the whole codebase.

### Step 3: Anchor lookup

Locate the anchors file in this order, using the first one found:
1. `./docs/estimate-anchors.yaml` (repo-local, preferred — calibrated to the codebase the ticket touches)
2. `./.claude/estimate-anchors.yaml` (repo-local alternative)
3. `anchors.yaml` in the same skill directory (bundled fallback — generic wireframe-shaped anchors)

If a repo-local file exists, use it exclusively. Do not merge with the bundled file — the local file is the source of truth for that repo's calibration. Mention in the output which anchor file was used.

Extract area + type signals from the ticket and find the top 3 closest anchors by similarity of:
- `area` and `type` field overlap
- Summary similarity to the new ticket's work
- Size diversity (don't pick all anchors of the same size)

If Linear MCP is available, also query for the 1-2 most-recent closed tickets with overlapping labels and add them to the candidate pool. The curated `anchors.yaml` remains primary.

Pick the single best match. If no anchor is a strong match, pick the closest in scope and explicitly note "loose analogy" in the output.

### Step 4: Set baseline size

The chosen anchor's recorded `size` is the baseline. The anchor's `risk_profile` is reference-only — do not use it to score the new ticket.

### Step 5: Score the 5 risk dimensions

Score each dimension Low / Med / High with a one-line rationale grounded in what was read.

**1. Requirements ambiguity**
- Low — Acceptance criteria explicit; edge cases addressed; design pinned down.
- Med — A few decisions during implementation (copy, validation, an edge case). No stakeholder loop needed.
- High — Multiple plausible interpretations; product/design judgment required. Scope may shift mid-flight.

**2. Codebase territory**
- Low — Well-trodden area; clear precedent; the agent can find examples easily.
- Med — Somewhat familiar; the specific pattern has one or two novel aspects. Some exploration first.
- High — Unfamiliar area, or no precedent for the pattern. Significant discovery; likely a new pattern. High rework risk.

**3. Cross-cutting surface**
- Low — 1-3 files in one module. Small review surface.
- Med — One feature area broadly OR thin slice across two areas. Some regression risk.
- High — Multiple modules/systems; broad review surface; meaningful regression risk.

**4. External dependencies / verification difficulty**
- Low — Self-contained. Easy to verify locally.
- Med — Needs one external piece (config, fixture, third-party call) OR a tedious-but-doable multi-step verification.
- High — Another team/third party, data migration, infra change, or behavior hard to reproduce (time-based, race-y).

**5. Architectural trade-offs**
- Low — No real design decisions. "Right" approach is obvious.
- Med — One or two design choices with real trade-offs (where an abstraction lives, extend vs replace). Resolvable in an hour.
- High — Significant design weight: introduces or shifts an abstraction, long-term implications, multiple defensible approaches.

**Before proceeding to Step 6:** check the escalation criteria in the **Escalation** section below. If any criterion is met, emit the grooming output and stop — do not produce a size.

### Step 6: Apply inflation rules

Compute points: High = 2, Med = 1, Low = 0. Max total = 10.

| Total | Bump from baseline |
|-------|---------------------|
| 0-2 | +0 |
| 3-4 | +1 |
| 5-7 | +2 |
| 8-10 | +3 (cap at XL) |

**Architectural override:** If Architectural is High, the final bump must be at least +1. If the formula already yields +1 or more, the override is satisfied by the formula. The output **must** include a line stating one of:
- `Architectural override: NOT applicable (Architectural is not High)`
- `Architectural override: TRIGGERED — formula said +0, raised to +1`
- `Architectural override: SATISFIED BY FORMULA (bump already ≥1)`

**Cap:** Final size cannot exceed XL.

**Hour-band sanity check:** Mentally check whether the final size's hour band feels right for the work. If it feels obviously wrong (e.g., math says S but the ticket clearly will take 2 days), explain the discrepancy in the output's Notes section. Do not override the formula silently.

### Step 7: Output and offer Linear update

Print the breakdown in chat using the Standard Output Format below (see the **Output formats** section). Then prompt the user with the Linear update options as defined in the **Linear write-back** section below.

## Escalation: when to bail to "needs grooming"

This is a model-judgment call, not formula-triggered. Bail out and emit the grooming output instead of a size when any of the following hold:
- The ticket description is essentially empty (a sentence or less) and there are no comments to clarify
- During risk scoring, the open questions multiply rather than resolve — the skill cannot articulate a defensible Med/High for Ambiguity because it does not even understand the scope
- Two or more risk dimensions cannot be scored confidently because the information needed to score them isn't in the ticket or readable from the repo

In all other cases, produce an estimate. Ambiguity is a normal risk factor that inflates the size — do not bail just because the ticket is fuzzy.

## XL handling

When final size is XL, produce the normal output, then append:

> This is XL. Want me to suggest a decomposition into 2-3 smaller tickets?

If the user says yes, propose splits based on the work that drove the size up (e.g., separate the architectural design ticket from the implementation; split cross-cutting work by module). Estimate each proposed split.

## Output formats

### Standard estimate output

```
{issue-id} — "{title}"
═══════════════════════════════════════════════

Size: {SIZE}  ({hour-band})

Baseline from anchor: {anchor-id} "{anchor-title}" ({anchor-size})
Bump applied: +{n} ({total-points} risk points)

Risk breakdown:
  Ambiguity        {L/M/H}   {one-line rationale}
  Territory        {L/M/H}   {one-line rationale}
  Cross-cutting    {L/M/H}   {one-line rationale}
  External/verify  {L/M/H}   {one-line rationale}
  Architectural    {L/M/H}   {one-line rationale}

Notes:
  - Architectural override: {NOT applicable | TRIGGERED — formula said +0, raised to +1 | SATISFIED BY FORMULA}
  - Confidence: {high | medium | low} — {reason}

Suggested Linear update:
  • Set estimate: {SIZE} (numeric: {numeric-value})
  • Post comment: full breakdown above
```

Always include the Architectural override line, even when not triggered. Always include the confidence line.

### Grooming escalation output

```
{issue-id} — NEEDS GROOMING

The skill couldn't confidently estimate this ticket. Key questions:
  1. {specific unresolved question}
  2. {specific unresolved question}
  3. {specific unresolved question}

Recommend resolving these in the ticket, then re-running /estimate.
```

List at least 2 and at most 5 specific questions. Questions must be specific enough that answering them would materially change the estimate.

## Linear write-back

After displaying the standard output, prompt:

> Update {issue-id}? Options: `yes` / `size only` / `comment only` / `no`

Mapping:
- `yes` — set estimate field + post comment with full breakdown
- `size only` — set estimate field, no comment
- `comment only` — post comment, no estimate change
- `no` — display only, no writes

**Estimate field mapping:** Linear's estimate field is numeric. Default mapping (Fibonacci): XS=1, S=2, M=3, L=5, XL=8. If the user's Linear workspace uses a different scale, ask once and remember for the session. If the workspace has estimates disabled, skip the estimate option and only offer the comment.

Use `mcp__claude_ai_Linear__save_issue` to update the estimate field. Use `mcp__claude_ai_Linear__save_comment` to post the comment. Never write without explicit user confirmation.

## Out of scope (do not attempt)

- Tracking actual-vs-estimated for accuracy reporting
- Estimating multiple tickets in a batch
- Estimating tickets that aren't in Linear (no pasted-text mode)
- Auto-learning calibration from past estimates
- Estimating epics (parent issues with sub-issues) — for an epic, recommend estimating each sub-issue individually and summing

## Anchor data format reference

Anchor files (repo-local `docs/estimate-anchors.yaml` or bundled `anchors.yaml`) use this format:

```yaml
- id: anchor-001
  title: "<short title of the past ticket>"
  size: <XS|S|M|L|XL>
  area: <free-form area string>
  type: <feature|bug|refactor|infra|chore>
  summary: "<1-2 sentence description of what the work was>"
  risk_profile:
    ambiguity: <Low|Med|High>
    territory: <Low|Med|High>
    cross_cutting: <Low|Med|High>
    external_verification: <Low|Med|High>
    architectural: <Low|Med|High>
  linear_ref: <optional Linear issue ID for traceability>
```

`area` and `type` are matched by similarity, not exact string equality. The `risk_profile` is reference-only and is NOT used in scoring new tickets.
