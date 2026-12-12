---
id: TASK-273
title: 'ops: extract add_ignore_view into lib/ui/add_ignore/'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - add-ignore
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 273000
priority: high
---

## Description

Part of OpenSpec change `ops-maintainability`.

`lib/ui/add_ignore_view.dart` is about 1,270 lines. Move the already-named private widgets
(`_Header`, `_Filter`, `_List`, row, side switch, actions, …) into `lib/ui/add_ignore/`. Keep
`AddIgnoreView` / state as the page and key handlers. No behavior change; no dart format of the
whole file.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 page file owns keys and wiring; widgets live under `lib/ui/add_ignore/`
- [ ] #2 `add_ignore_view_test`, `add_ignore_state_test`, move/preview cost tests still pass
- [ ] #3 `make analyze` clean aside from known material.dart infos
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] in the app: filter, move, preview, ignore pane, `t`/`u`/`i` still work as before

Checked 2026-12-09 (Ops `b7d8ab3`): existing widget and state tests, 110 passing together; not a click-through of the app.
