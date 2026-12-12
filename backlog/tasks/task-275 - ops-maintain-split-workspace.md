---
id: TASK-275
title: 'ops: split Workspace internals behind the same public API'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - tasks
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 275000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`.

`lib/tasks/workspace.dart` is about 1,020 lines. Extract load/reload, git side effects,
milestone/archive helpers, and planning watch into helpers or libraries. Keep `Workspace` as the
façade `ChangeNotifier` so UI imports stay stable.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 public `Workspace` API unchanged for callers
- [ ] #2 `workspace_test`, `workspace_reload_test`, `tasks_view_test` (as needed) pass
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Tasks load, facet switch with a filter, and a checkbox edit still work

Checked 2026-12-09 (Ops `b7d8ab3`): existing widget and state tests, 110 passing together; not a click-through of the app.
