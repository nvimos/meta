---
id: TASK-424
title: 'ops ui: a debug bar button panel, and hover mode naming what the mouse is over'
status: To Do
assignee: []
created_date: '2026-12-21'
labels:
  - project:ops
  - ui
  - debug-bar
dependencies: []
ordinal: 424000
priority: medium
---

## Description

Change: `ops-polish-2026`. The debug bar (`lib/ui/debug_bar.dart`) has no buttons today. It
should get a small panel of buttons: a square laid out as a grid of nine slots, so later toggles
have a place to go. Only one button is needed now: it toggles hover mode.

In hover mode the debug bar keeps the focus label and adds a hover label, in the same shape
(same fields as the focus one), showing the element the mouse is over as the active item. Moving
the mouse in the UI updates it live: the point is to move the mouse around and read which element
is under it, without clicking. Hover mode off leaves the debug bar as it is today.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the debug bar shows a button panel: a square grid of nine slots with the hover toggle in one of them
- [ ] #2 the toggle turns hover mode on and off, and it reads as pressed while on
- [ ] #3 in hover mode a hover label shows the element under the mouse, in the same shape as the focus label, and the focus label stays
- [ ] #4 moving the mouse over different elements updates the hover label (widget test with mouse moves)
- [ ] #5 hover mode off: the debug bar is as it is today (no hover label)
- [ ] #6 analyze clean

## Notes

The hovered element is whatever a root-level `MouseRegion`/`MouseTracker` sees; the debug bar
reads it from a notifier, the way it reads the focus today. Do not steal focus or change the
element's state by hovering.
