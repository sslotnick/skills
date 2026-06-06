<!-- TEMPLATE: Tier 3. One copy per bounded context. Copy to TARGET repo as
     `docs/agents/subsystems/<name>.md`. Delete guidance comments in the generated file. -->

# Subsystem: <name>

## Responsibility
<1–2 sentences: what this subsystem is responsible for, and where its edge is.>

## Entry points
<!-- Where execution enters this subsystem. file:line pointers. -->
- `<path/to/file.ext:NN>` — <what enters here>.

## Key files
<!-- The handful of files that matter, as file:line pointers with one-line roles.
     Don't list everything — list what an agent must read first. -->
- `<path/to/file.ext:NN>` — <role>.

## Invariants
<!-- What must always hold in this subsystem. Breaking these is a bug even if tests pass. -->
- <Invariant>.

## Gotchas
<!-- Footguns local to this subsystem. -->
- <Surprising behavior> — <what to do>.
