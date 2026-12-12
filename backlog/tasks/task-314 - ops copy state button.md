---
id: TASK-314
title: 'ops copy state: put what is on screen on the clipboard as text'
status: Needs Test
assignee: []
created_date: '2026-12-12'
labels:
  - project:ops
  - debug
dependencies: []
ordinal: 314000
---

## Description

Debug build only: a status bar button copies a header (focus, mode, selection, filters) and the
visible text pane by pane, to paste into a chat and ask about.

Change: `openspec/changes/ops-copy-state/`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the button is in debug builds and copies a header and the visible text
- [x] #2 Tasks lists facets, task list and task detail apart
- [ ] #3 the other modes name their panes
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] In Tasks, Inbox: Copy state, paste, and the text matches what the window shows
