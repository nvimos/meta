# Initiatives in Ops

Tags: ops, planning, ui
Status: Draft, thin outline (2026-12-07)

## Why

An initiative is a long-term goal that spans several projects, such as "verification first". A
milestone says when; an initiative says what the work adds up to, and can outlive several
milestones. Ops shows milestones and knows nothing about initiatives, so such a goal is only visible
by reading proposals one at a time.

This is mostly a matter of the interface.

## What it might do

- List the initiatives, each with its goal.
- Show the proposals and tasks that belong to one, across projects, and how far they are.
- Put a proposal or task into an initiative from the interface.

## Data

- For now in the planning repo only: an `Initiative:` line in a proposal, a tag or key on a task.
  Not in Linear.
- A first idea, not decided: `backlog/initiatives/i-0 - verification-first.md`, shaped like the
  milestone files.

## Related

`verify-agent-work` is the first initiative; its part 7 is this work.

## Open questions

- Where in Ops: a view in the Tasks mode, beside milestones, or something of its own?
- Does each initiative get a file, or is the `Initiative:` line enough?
- How are projects told apart when all their planning is in one repo?
- Does Backlog.md leave an unknown folder and line alone? From its source (MrLesk/Backlog.md,
  `main` at `236629be15`, read 2026-12-07, nothing run): yes for what was read.
  - folder: setup only creates its own folders, and saving a record removes or overwrites no other
    file (`constants/index.ts`; `ensureBacklogStructure`, `saveTask` and the comment on
    `writeRecordFile` in `file-system/operations.ts`)
  - unknown task front matter keys (`initiative:`, `milestone_id:`) are kept as written when a task
    or draft is saved (`stringifyFrontmatter` in `markdown/frontmatter.ts`, called by
    `serializeTask` in `markdown/serializer.ts`)
  - an `Initiative:` line in a task body stays with the body, outside the sections Backlog.md
    rewrites (`serializer.ts`)
  - in Ops, an `Initiative:` line in a proposal is not parsed and does not disturb `Status:` or
    `Milestone:` (`lib/tasks/model.dart`, `edits.dart`); setting a milestone for the first time
    writes its lines right under `Status:`, above an `Initiative:` line that sat there
  - not checked: the installed Backlog.md version, which may be older; promoting, demoting and
    renumbering tasks; a run of the CLI
