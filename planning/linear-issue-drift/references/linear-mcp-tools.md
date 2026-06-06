# Linear MCP Tools Reference

Quick reference for Linear MCP operations used by the drift checker skill.

---

## Fetching Issues

```
# Get a single issue by ID (e.g. "ENG-123")
linear_get_issue(id: "ENG-123")
```

Returns: id, title, description, state, priority, labels, assignee, team, comments,
parent { id, title }, children { nodes { id, title, description, state } }, createdAt, updatedAt, url

```
# Search issues by keyword
linear_search_issues(query: "keyword", first: 10)

# List issues with filters
linear_list_issues(
  teamId: "TEAM-ID",        # optional
  stateId: "STATE-ID",      # optional — filter by workflow state
  labelIds: ["LABEL-ID"],   # optional
  assigneeId: "USER-ID",    # optional
  first: 20                 # max results (cap at 20 for batch mode)
)
```

---

## Fetching Sub-issues (Children)

Children are returned as part of the parent issue fetch:

```
linear_get_issue(id: "ENG-100")
# Access via: result.children.nodes — array of { id, title, description, state }
# Then fetch each child individually for full details:
linear_get_issue(id: "ENG-101")
linear_get_issue(id: "ENG-102")
```

If children aren't returned in the initial fetch, use:
```
linear_list_issues(parentId: "ENG-100", first: 50)
```

---

## Fetching Comments

Comments are included in the issue response:
```
linear_get_issue(id: "ENG-123")
# Access via: result.comments.nodes — array of { id, body, createdAt, user { name } }
```

---

## Filtering Issues for Batch Mode

```
# Get all "In Progress" issues for a team
linear_list_teams(first: 10)          # find team ID
linear_list_issue_statuses(...)       # find state IDs
linear_list_issues(
  teamId: "TEAM-ID",
  stateId: "IN-PROGRESS-STATE-ID",
  first: 20
)

# Get issues by label
linear_list_issues(
  labelIds: ["LABEL-ID"],
  first: 20
)
```

---

## Updating an Issue

```
linear_update_issue(
  id: "ENG-123",
  input: {
    description: "New description (markdown supported)"
    stateId: "STATE-ID"     # optional: change workflow state
    priority: 2             # optional: 0=no, 1=urgent, 2=high, 3=medium, 4=low
  }
)
```

---

## Adding a Comment

```
linear_create_comment(
  input: {
    issueId: "ENG-123",
    body: "Comment text (markdown supported)"
  }
)
```

---

## Closing an Issue

Closing requires the ID of the target workflow state (e.g. "Done" or "Cancelled"):

```
# Step 1: Find available workflow states for the team
linear_list_issue_statuses(teamId: "TEAM-ID")
# Returns states with { id, name, type } — type is "completed" or "cancelled" for closed states

# Step 2: Update the issue to that state
linear_update_issue(
  id: "ENG-123",
  input: { stateId: "DONE-STATE-ID" }
)
```

For bulk close, iterate through the list and call this for each issue. Report progress as you go.

---

## Unlinking a Sub-issue from its Parent

```
linear_update_issue(
  id: "ENG-101",
  input: { parentId: null }   # removes parent relationship
)
```

---

## Creating a New Sub-issue

```
linear_create_issue(
  input: {
    title: "Sub-issue title",
    description: "Description",
    teamId: "TEAM-ID",
    parentId: "ENG-100"   # links as child of parent
  }
)
```

---

## Getting Teams and Workflow States

```
linear_list_teams(first: 10)
# Returns: id, name, key (e.g. "ENG"), states { nodes { id, name, type } }

linear_get_team(id: "TEAM-ID")
# Returns detailed team info including all workflow states
```

---

## Notes

- Issue IDs are like "ENG-123" (team prefix + number)
- Descriptions use markdown — preserve formatting when rewriting
- State transitions may be restricted by team workflow settings
- Always confirm with the user before making any writes (update, comment, close, create)
- In batch mode, collect all planned actions first, show to user, get one confirmation, then execute
