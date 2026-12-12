---
id: TASK-201
title: 'ops dev icon: a wrench on the debug build''s icon'
status: Done
assignee: []
created_date: '2026-11-23'
labels:
  - project:ops
  - build
dependencies: []
ordinal: 201000
---

## Description

ops: the dev (debug) build and the release build look the same in the taskbar. The dev build gets the ops icon with a small wrench over it (handle from the bottom-right corner, head toward the centre); release, single and the GitHub release keep the plain icon. `Runner.rc` picks the icon by `_DEBUG`, so nothing is swapped before a build.

Change: `openspec/changes/ops-dev-icon/`

Merged into `main` (`PR-dev-icon`, ops `9f20ef2`, merge `96edefd`).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `ops-dev.svg` with the wrench; it reads at 16 px
- [x] #2 `make icon` builds both icons
- [x] #3 a debug build shows the wrench in the exe, window and taskbar; a release build doesn't
  (checked 2026-11-30 by build and by reading the running windows' icons: a fresh Debug build
  from `main` registers the wrench icon as its window's `GCL_HICON` and a fresh Release build the
  plain ring — the same HICON Windows draws in the title bar, the taskbar and Alt+Tab, read with
  `GetClassLongPtr`, no screenshot)
<!-- AC:END -->

## Notes

- 2026-11-30: merged (`PR-dev-icon`, `9f20ef2`); the window and taskbar look is open.
- 2026-11-30: the window and taskbar check closed without a screenshot: fresh Debug and Release
  builds from `main` were started, and the icon each window registers (`GCL_HICON`, the same HICON
  the title bar, taskbar and Alt+Tab draw) was read with `GetClassLongPtr`: the wrench in Debug, the
  plain ring in Release. Done by test, not by eye.
