---
name: wireframe-sync
description: Sync wireframe designs from a separate repository into a production react-router v7 codebase. Use whenever the user asks to apply wireframes, sync designs, update layouts to match wireframes, implement a wireframe in production code, or references transferring UI from a wireframe/prototype repo to a production app. Also use when the user says "sync", "apply wireframe", "match the wireframe", "update to match the design", or mentions both a wireframe repo and a production repo in the same request.
---

# Wireframe Sync Skill

Transfers UI designs from a wireframe repository into a production react-router v7 (framework mode) codebase. The key challenge this skill solves: a single-pass "make it match the wireframe" approach fails because it conflates cosmetic styling, component structure, and data layer changes into one ambiguous task. This skill separates those concerns into reviewable phases.

## Prerequisites

Before starting, confirm these with the user if not already known:

- **Wireframe repo path**: The absolute path to the wireframe repository (e.g., `~/code/yardstone/wireframe-viewer`)
- **Production repo path**: The absolute path to the production react-router v7 app (this may be the current working directory)
- **Design stack**: Understand the layers in play. These are complementary, not alternatives:
  - **Design skill** (e.g., Impeccable): A Claude Code skill that guides design decisions — spacing rhythm, visual hierarchy, layout patterns. It shapes *what* good output looks like. If the Impeccable skill is installed, it will already be influencing Claude's design judgment during this workflow.
  - **CSS framework** (e.g., Tailwind): The utility classes that implement styling in code. This is *how* design decisions get expressed in markup.
  - **Project design spec**: A project-specific document (e.g., a markdown file) defining the chosen subset of values — your color palette, spacing scale, component patterns, typography choices. If this exists, read it during Phase 1.
- **Target**: Which specific wireframe/feature to sync (a route name, feature name, or directory)

## Workflow Overview

This skill operates in four sequential phases. **Stop after each phase and present the results to the user for review before proceeding.** Never combine phases into a single pass.

```
Phase 1: Analyze  →  Phase 2: Cosmetic  →  Phase 3: Structural  →  Phase 4: Data Layer
(read-only)          (CSS/layout only)      (components/props)       (loaders/actions/API)
```

---

## Phase 1: Analysis (Read-Only — No Code Changes)

This phase produces a change plan. Do not modify any files.

### Step 1.1: Read the wireframe

Check if a manifest file exists at `{wireframe_repo}/{feature}/manifest.yaml` (or `.yml`). If it exists, read it first — it contains explicit intent that is more reliable than inferring from code.

Whether or not a manifest exists, also read the wireframe component source files. Pay attention to:

- **Layout structure**: Grid/flex patterns, sidebar vs. main content, responsive breakpoints
- **Component boundaries**: What are the distinct UI components? What props do they accept?
- **Styling approach**: Note the Tailwind classes used for spacing, color, typography, and layout. If the wireframe was built with the Impeccable skill, its output will reflect considered design choices (consistent spacing rhythm, intentional hierarchy) — these are worth preserving, not just the raw class names. Also check whether the wireframe's Tailwind classes match the production app's Tailwind config or use values that would need to be added.
- **Interactive states**: Hover, loading, error, empty states shown in the wireframe
- **Data shape**: What data does the wireframe assume is available? Look at hardcoded/mock data in the wireframe to understand the expected shape

### Step 1.2: Read the production code

For the corresponding route or feature in the production app, read:

- The route module file (look for `loader`, `action`, `default` export, `meta`, `links`)
- All components imported by the route
- Any shared components from a common/shared directory that are used
- The current data fetching pattern (what the loader returns, what shape the data has)
- Current error boundaries and loading states

### Step 1.3: Produce the change plan

Output a structured plan organized into three categories. For each item, be specific about *which files* and *which lines/sections* are affected.

**Format your plan like this:**

```
## Change Plan: {feature name}

### COSMETIC (Phase 2) — Low risk, styling only
These changes modify only CSS, class names, layout containers, and visual properties.
No component logic, props, state, or data fetching is touched.

- [ ] {specific change with file path}
- [ ] ...

### STRUCTURAL (Phase 3) — Medium risk, component changes
These changes affect component hierarchy, props, or introduce new components.
Existing data fetching and business logic are preserved.

- [ ] {specific change with file path}
- [ ] ...

### DATA LAYER (Phase 4) — Higher risk, backend/data changes
These changes affect loaders, actions, API endpoints, or data shapes.

- [ ] {specific change with file path}
- [ ] ...

### GAPS & QUESTIONS
Things the wireframe implies that can't be resolved without user input:

- {question or ambiguity}
- ...
```

**Important rules for the change plan:**

- If the wireframe shows UI that depends on data the production app doesn't currently have, list it under DATA LAYER *and* under GAPS & QUESTIONS. Do not silently stub this data.
- If the wireframe uses a component that doesn't exist in production, list it under STRUCTURAL and note whether it needs to be created from scratch or adapted from an existing component.
- If you're unsure whether a change is cosmetic or structural, classify it as structural. It's better to be cautious.

**Stop here and present the plan to the user.** Wait for approval or adjustments before proceeding to Phase 2.

---

## Phase 2: Cosmetic Changes (Styling and Layout Only)

Apply only the items listed under COSMETIC in the approved change plan.

### Rules for this phase

1. **Touch only styling concerns**: CSS classes, Tailwind utilities, Impeccable tokens, inline styles, CSS modules, layout containers (divs/sections used purely for layout)
2. **Do not change**: Component names, prop interfaces, state management, event handlers, data fetching, conditional rendering logic, or imports of data/hooks
3. **Preserve responsive behavior**: If the production code has responsive styles, update them to match the wireframe's responsive behavior. Don't remove responsiveness.
4. **Respect the design stack**: The wireframe was likely built with Impeccable guiding design quality and Tailwind providing the utility classes. When syncing to production:
   - **Tailwind classes are the implementation** — use them in the production code just as the wireframe does
   - **Impeccable's influence is implicit** — the wireframe's spacing rhythm, visual hierarchy, and layout choices reflect Impeccable's guidance. Preserve these qualities rather than flattening them into simpler patterns.
   - **Project design spec takes priority** — if the project has a design spec document (markdown, Figma tokens, etc.) that defines specific values (e.g., "primary color is blue-600", "card radius is rounded-lg"), use those values even if the wireframe used slightly different ones. The wireframe may have been built before the spec was finalized.
   - If the wireframe uses Tailwind classes that aren't in the production app's Tailwind config (custom colors, extended spacing), flag this rather than silently adding config.
5. **One commit per logical group**: Group related styling changes (e.g., "update card component spacing and shadows") into single commits with clear messages

### After applying cosmetic changes

Summarize what changed:

```
## Phase 2 Complete: Cosmetic Changes

### Files modified:
- path/to/file.tsx — {what changed}
- ...

### What to test:
- {specific visual checks the user should verify}

### Ready for Phase 3? (y/n)
```

**Stop here and wait for user confirmation before proceeding.**

---

## Phase 3: Structural Changes (Components and Props)

Apply only the items listed under STRUCTURAL in the approved change plan.

### Rules for this phase

1. **Preserve all existing data flow**: If a component currently receives data via props from a loader, keep that data flow intact even if you're restructuring the component tree. Wire props through correctly.
2. **Preserve all error handling**: Error boundaries, try/catch blocks, fallback UI — these survive unchanged unless the plan explicitly replaces them.
3. **Preserve all loading states**: Suspense boundaries, skeleton screens, loading spinners — keep them functional. You may restyle them (that was Phase 2) but don't remove them.
4. **New components**: When creating new components that the wireframe introduces, build them to work with the production app's existing data shape. Don't reshape data to match the wireframe's mock data.
5. **react-router v7 specifics**:
   - Don't convert server-side loader patterns to client-side `useEffect` fetching
   - Preserve `useLoaderData`, `useActionData`, `useFetcher` patterns
   - Keep `meta` and `links` exports functional
   - If the wireframe implies navigation changes, update route configuration properly rather than using client-side routing hacks

### After applying structural changes

Summarize with the same format as Phase 2, including specific integration points to test.

**Stop here and wait for user confirmation before proceeding.**

---

## Phase 4: Data Layer Changes (Loaders, Actions, API)

Apply only the items listed under DATA LAYER in the approved change plan.

### Rules for this phase

1. **Only proceed on items the user approved**: Some data layer changes may have been deferred or deprioritized. Only implement what was explicitly approved.
2. **Loader changes**: When modifying what a loader returns, maintain backward compatibility with components that consume the data unless those components were already updated in Phase 3.
3. **New API endpoints**: If the wireframe requires data that doesn't exist yet, discuss with the user whether to:
   - Add a real endpoint (if the backend is in scope)
   - Create a temporary mock/stub with a clear TODO marker
   - Defer entirely
4. **Type safety**: If the project uses TypeScript, update type definitions to match any data shape changes. Don't use `any` to paper over mismatches.
5. **Validation**: If adding or modifying `action` functions, include proper form validation that matches what the wireframe implies.

### After applying data layer changes

Provide a final summary covering all four phases:

```
## Wireframe Sync Complete: {feature name}

### Summary of all changes:
- Phase 2 (Cosmetic): {brief summary}
- Phase 3 (Structural): {brief summary}
- Phase 4 (Data Layer): {brief summary}

### New dependencies added: {list or "none"}

### Files to review:
- {list of all modified files}

### Test checklist:
- [ ] {specific things to verify}
```

---

## Working With Manifests

If the wireframe repo uses manifest files (`manifest.yaml`), the manifest takes precedence over inference from code. See `references/manifest-schema.md` for the full schema and examples.

To generate a manifest for a wireframe that doesn't have one yet, you can use this approach:

1. Read the wireframe source code
2. Analyze it against the schema in `references/manifest-schema.md`
3. Generate a draft manifest and present it to the user for review
4. Save it to `{wireframe_repo}/{feature}/manifest.yaml`

Manifests dramatically reduce ambiguity and are worth the upfront investment, especially for complex features.

---

## Common Pitfalls

These are the failure modes that cause the most rework. Stay alert for them:

- **Silent data stubbing**: The wireframe shows a "recent activity" section but the production app has no activity API. Don't create a hardcoded array and move on. Flag it.
- **Dropping error states**: The wireframe may not show error states (wireframes often don't). That doesn't mean you should remove the production app's error handling.
- **Responsive regression**: The wireframe may only show a desktop layout. Don't remove the production app's mobile responsive styles unless the wireframe explicitly shows a new mobile layout.
- **Import path drift**: When moving components around during structural changes, double-check that all import paths are updated, including in test files.
- **Losing form functionality**: If the wireframe shows a redesigned form, make sure the form still submits to the correct `action` and handles validation the same way.
- **Over-applying wireframe patterns**: Wireframes often use simplified patterns (e.g., `useState` for everything) because they don't need real data. Don't replace production patterns like `useFetcher` or server state with simpler wireframe patterns.
- **Not following production coding guidelines and standards**: Ensure you are following coding and architecture standards laid out in the production app's CLAUDE.md and cursor rule files 
