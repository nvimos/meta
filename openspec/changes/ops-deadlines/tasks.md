# Tasks

Proposal: `ops-deadlines`. Backlog: TASK-293 … TASK-295.

Built and merged into Ops `main` (2026-12-08): `ba4a3a2`, `85d3865`, `417ab90`.

## 1. Record (TASK-293)

- [x] 1.1 read `due_date` of tasks and `Due:` of proposals; a bad value is ignored, not rewritten
- [x] 1.2 line edits that set and clear them

## 2. The Deadlines facet (TASK-294)

- [x] 2.1 sidebar entry under Inbox, with its count
- [x] 2.2 the grouped list, keys and detail as in the other lists, the empty state

## 3. Set and show (TASK-295)

- [x] 3.1 the Due menu in the task and proposal detail
- [x] 3.2 the date on rows and in the detail, with colours and tooltip
- [x] 3.3 `PLAN.md`, Help, tests

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] open Deadlines on this planning repo; TASK-292 shows with 24 January 2027
- [ ] set and clear a date from the menu, then look at the file
- [ ] look at the colours and groups, and say what to change
