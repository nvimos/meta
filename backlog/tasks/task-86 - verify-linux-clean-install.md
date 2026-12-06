---
id: TASK-86
title: 'verify linux clean install'
status: To Do
assignee: []
created_date: '2026-11-08'
labels:
  - nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 86000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

verify a clean-machine install on Linux, not just Windows

- tests/startup covers a clean clone on Windows only

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".
- manual install tests from `legacy/nvim-config/todo-2026.md` (2026-11-08)

## Acceptance Criteria

- [ ] #1 test on a termux
- [ ] #2 test on a VPS / free shell
- [ ] #3 try it in an isolated NVIM_APPNAME profile

## Progress

- 2026-12-06: not done: needs a Linux or WSL machine, and none was used in this round. What could be checked from here:
  `bootstrap.sh` (TASK-116) passes `sh -n`; `tests/Makefile` still sets `SHELL := pwsh.exe`, so the tests will not run on
  Linux as they are (found in `dependencies.md`); nvim-treesitter `main` wants Neovim 0.12+.

## Original notes

```markdown
- [ ] verify a clean-machine install on Linux, not just Windows (2026-11-08)
  - tests/startup covers a clean clone on Windows only
```
