---
id: TASK-402
title: 'nvim tests: F2 menu, which-key, option toggles, winbar, Ops commands'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 402000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-107, TASK-108, TASK-125, TASK-123, TASK-129, TASK-76, TASK-77, TASK-78.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: the F2 context menu and its actions (git add, git config), which-key groups and layouts, `Toggle` / `Cycle` option commands, plugin windows named in the winbar, the Ops frontend commands. Extend `tests/f2` and `tests/map-plugin`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [ ] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [ ] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->
