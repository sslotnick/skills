# Wireframe Manifest Schema

A manifest file (`manifest.yaml`) lives alongside wireframe source code and explicitly declares what the wireframe intends — its layout, components, data needs, and any backend changes required. This eliminates the guesswork of inferring intent from wireframe JSX/TSX code.

## When to use manifests

Manifests are most valuable for:
- Complex features with both cosmetic and data layer changes
- Features where the wireframe uses simplified/mock data patterns
- Multi-route features where changes span several files
- Features where multiple people may be working on the sync

For simple cosmetic-only updates (e.g., "change the card border radius"), a manifest is overkill — just describe the change directly.

## Full Schema

```yaml
# ─── Identity ────────────────────────────────────────────────────
route: /path/to/route          # The production route this wireframe targets
feature: feature-name           # Human-readable feature identifier
description: >                  # What this wireframe represents
  One or two sentences explaining the design intent

# ─── Layout ──────────────────────────────────────────────────────
layout:
  structure: >                  # Plain English description of the layout
    sidebar + main content area with 3-column card grid
  breakpoints:                  # Responsive behavior (if specified in wireframe)
    - "mobile: single column stack"
    - "tablet: 2 column grid"
    - "desktop: 3 column grid with sidebar"
  notes: >                      # Any layout-specific context
    Sidebar collapses to hamburger menu on mobile

# ─── Components ──────────────────────────────────────────────────
components:
  - name: ComponentName
    purpose: >                  # What this component does in the UI
      Displays a single KPI metric with trend indicator
    visual_notes: >             # Key visual characteristics
      Rounded corners (8px), subtle shadow, icon left-aligned with label
    props:                      # Expected prop interface
      - label: string
      - value: string | number
      - icon: ReactNode
      - trend: { direction: up | down | flat, percentage: number }
    states:                     # UI states this component should handle
      - default
      - loading: "Skeleton placeholder with shimmer"
      - error: "Dash with muted text"
      - empty: "Zero with neutral trend"
    existing_component: null    # If this maps to an existing production component, name it
    # Example: existing_component: StatCard — means update StatCard, don't create new

  - name: ActivityFeed
    purpose: Recent activity list with timestamps
    visual_notes: >
      Scrollable container, max-height 400px, grouped by date headers
    props:
      - activities: Activity[]
      - maxItems: number
    states:
      - default
      - loading: "3 skeleton rows"
      - empty: "Friendly empty state with illustration"
    existing_component: null

# ─── Data Requirements ───────────────────────────────────────────
data_requirements:
  existing_data:                # Data the production app already provides
    - loader: /dashboard        # Which loader provides it
      fields:                   # Specific fields used by the wireframe
        - stats.totalRevenue
        - stats.activeUsers
        - stats.conversionRate
      notes: "Currently available, no changes needed"

  new_data:                     # Data the wireframe needs that doesn't exist yet
    - field: stats.trend
      type: "{ direction: 'up' | 'down' | 'flat', percentage: number }"
      source: "Needs to be computed from historical stats"
      blocking: true            # true = wireframe can't work without this

    - field: recentActivity
      type: "Activity[]"
      source: "New API endpoint needed"
      blocking: true

# ─── Backend Changes ─────────────────────────────────────────────
backend_changes:
  modified_endpoints:
    - endpoint: "GET /api/stats"
      change: "Add 'trend' object to response"
      details: >
        Compute trend by comparing current period stats to previous period.
        Return { direction, percentage } for each metric.

  new_endpoints:
    - endpoint: "GET /api/activity"
      method: GET
      params:
        - name: limit
          type: number
          default: 20
      response_shape: >
        { activities: Array<{ id, type, description, timestamp, user }> }
      notes: "Paginated, sorted by timestamp descending"

  database_changes: []          # Any schema changes needed (empty if none)

# ─── Styling ─────────────────────────────────────────────────────
styling:
  css_framework: tailwind       # tailwind | css-modules | vanilla-css | etc.
  design_skill: impeccable      # impeccable | null — the Claude skill used during wireframe creation
  project_design_spec: null     # Path to project design spec if one exists (e.g., ./DESIGN.md)
  tailwind_classes_used:        # Key Tailwind classes so the syncer can verify they exist in production config
    - spacing: "gap-2, gap-4, gap-6, p-4, p-6"
    - colors: "bg-white, text-gray-900, text-gray-500, border-gray-200, bg-blue-600"
    - typography: "text-sm, text-base, text-lg, font-semibold, font-medium"
    - layout: "grid grid-cols-3, flex flex-col"
    - effects: "shadow-sm, rounded-lg"
  notes: >
    Wireframe was built with Impeccable guiding design decisions.
    The spacing rhythm and visual hierarchy are intentional — preserve
    them when mapping to production. If the production Tailwind config
    doesn't include a class used here, flag it rather than substituting.

# ─── Dependencies ────────────────────────────────────────────────
new_dependencies: []            # Any new npm packages required
# Example:
# - package: date-fns
#   reason: "Date formatting for activity feed timestamps"
#   already_in_production: false

# ─── Notes ───────────────────────────────────────────────────────
notes: >
  Any additional context the person syncing should know.
  For example: "The wireframe doesn't show mobile layouts yet —
  preserve existing mobile styles" or "The activity feed design
  is still being iterated, implement as a separate component
  so it's easy to swap later."
```

## Minimal Manifest

Not every wireframe needs the full schema. For simple cosmetic updates, this is enough:

```yaml
route: /settings/profile
feature: profile-redesign
description: Updated profile page with new card layout

layout:
  structure: Single column, centered content with max-width 720px

components:
  - name: ProfileCard
    purpose: User profile summary
    visual_notes: Full-width card with avatar, name, and bio
    existing_component: ProfileHeader

styling:
  css_framework: tailwind
  design_skill: impeccable
  tailwind_classes_used:
    - spacing: "p-4, p-6, gap-4"
    - effects: "rounded-lg"

notes: Cosmetic only — no data changes needed
```

## Generating Manifests

You can ask Claude Code to generate a manifest from existing wireframe code. Use a prompt like:

```
Look at the wireframe source in ~/wireframes/{feature}/ and generate
a manifest.yaml following the schema in this skill's references.
Focus on being explicit about data requirements — flag anything the
wireframe assumes that the production app might not have.
```

Review the generated manifest carefully before using it for sync. The manifest is only as good as its accuracy.
