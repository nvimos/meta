---
id: TASK-248
title: 'ops: an Active Directory header across the top, right of the rail'
status: Done
assignee: []
created_date: '2026-12-02'
labels:
  - ops
  - frontend
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 248000
---

## Description

ops: the Active Directory and the current branch sit in the status bar at the bottom
(`lib/ui/status_bar.dart`). That is not where I look for them. They move to a new header: one long
strip at the top of the window, right of the mode rail, across the whole rest of the interface.

- one shared widget, the same in every mode that has it: Log, History, Pull request, Changes,
  Add and Ignore
- it shows the Active Directory and the current branch (what the status bar shows today)
- the status bar keeps Neovim's file and cursor and the connection state, not the directory and
  branch
- the other modes (Tasks, Repos, Settings, Help) have no header

PLAN.md (the shell, the status bar) describes it in the same commit as the code.

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the five modes show the header at the top, right of the rail, the full width of the mode area
- [x] #2 it shows the Active Directory and the current branch, and follows a branch switch or a new directory
- [x] #3 the status bar no longer shows the directory and the branch
- [x] #4 one widget serves every mode; Tasks, Repos, Settings and Help have none
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Changes, Pull request, Add and Ignore, History, Log: the header shows the directory and branch at the top
- [x] switch the branch in Changes: the header follows at once
- [x] the status bar has no directory or branch any more
