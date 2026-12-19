---
id: TASK-407
title: 'ops: verify cases for remote branches in the picker, Changes and Pull request'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 407000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-257, TASK-259, TASK-260, TASK-261.

Write `tool/interactive/cases/verify-*.ps1` cases (see `tool/interactive/README.md`) and widget or Neovim tests for the Verify boxes of these tasks: remote branches in the pickers, remote-checkout of a dirty tree, the Changes and Pull request views on a remote branch. Use a throwaway repo with a bare repo as the remote. Cases that open the real window are written and checked with `list_cases.ps1`, but run only with the user's go-ahead (see the prompt): mark the run box `(blocked: needs the user's go-ahead for a real-window run)`. Everything that a widget or TestNvim test can prove is proved that way and run.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 each Verify box is proved by a widget/TestNvim test, a verify case, or left open with the reason
- [ ] #2 new widget and Neovim tests pass (`tool/test.ps1` with `-Flutter C:/tools/flutter/bin/flutter.bat`), analyze is clean
- [ ] #3 new verify cases parse and are listed by `tool/interactive/list_cases.ps1`
- [ ] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->
