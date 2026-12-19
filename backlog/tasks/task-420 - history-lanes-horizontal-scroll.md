---
id: TASK-420
title: 'ops history lanes: horizontal scroll / drag when lanes exceed the view'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - history
  - lanes
dependencies: []
ordinal: 420000
priority: medium
---

## Description

Change: `ops-history-lanes` (section: layout). The Lanes view can show more branches than fit
horizontally, but there is no horizontal scrollbar and no mouse-drag to pan. The user wants
click-and-drag panning (and/or a horizontal scrollbar) so the whole lane set is reachable.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 when the lanes exceed the viewport width, a horizontal scrollbar appears (or drag panning works)
- [ ] #2 dragging with the mouse pans the lanes horizontally
- [ ] #3 vertical scrolling still works and the two do not fight
- [ ] #4 a window case `verify-history-lanes-scroll` runs and its report is linked
<!-- AC:END -->

## Notes

Attached to openspec/changes/ops-history-lanes. Undecided whether scrollbar, drag, or both.