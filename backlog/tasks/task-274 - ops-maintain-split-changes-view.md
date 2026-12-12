---
id: TASK-274
title: 'ops: extract changes_view into lib/ui/changes/'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - changes
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 274000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`.

Same extract pattern as TASK-273 for `changes_view.dart` (~1,030 lines): sidebar, sections,
commit box, branch switcher, diff shell into `lib/ui/changes/`. Page keeps keys and wiring.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 widgets under `lib/ui/changes/`; page file remains the entry
- [ ] #2 `changes_view_test`, `changes_state_test`, and related diff tests pass
- [ ] #3 `make analyze` clean aside from known infos
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] stage, commit field, branch switcher, unified/split still behave

Checked 2026-12-09 (Ops `b7d8ab3`): existing widget and state tests, 110 passing together; not a click-through of the app.
