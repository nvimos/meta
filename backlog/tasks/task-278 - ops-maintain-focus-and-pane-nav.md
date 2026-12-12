---
id: TASK-278
title: 'ops: focus restore after dialogs, dirs gi, pane-nav note'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - focus
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 278000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`.

Add a small focus-restore helper for Escape from branch/head pickers (bugs.md: Alt+[/] die after
Shift+P/C). Fix Directories `gi` when returning to the filter (tests currently miss the live
failure). Add a short pane-nav comment or tiny doc beside `nav_keys` / reveal; audit modes for
clear drift only, no drive-by rewrites.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Escape after Shift+P and Shift+C leaves focus on a labelled node; Alt+[/] work
- [ ] #2 Directories `gi` from the list focuses the filter in the app
- [ ] #3 widget tests cover Escape restore; `gi` covered if a reliable repro exists
- [ ] #4 pane-nav note exists next to the shared helpers
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] reproduce both bugs.md steps; confirm fixed
  - verified 2026-12-09 in the real window with real keys, local backend, Ops `0a91b03`: `dirs-gi`
    (Down, then `gi`, twice) and `escape-alt-bracket` (Shift+C, Escape, Escape, Alt+])
  - Shift+P, Escape, Escape, Alt+] and Alt+[: a widget test only (`70ec0fa`)
- [x] update `bugs.md` statuses
  - both set to fixed (Ops `c424b4d`)
