---
id: TASK-400
title: 'nvim tests: gitsigns, diffview, oil, start dirs'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 400000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-104, TASK-105, TASK-128, TASK-61, TASK-62.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: gitsigns and diffview commands against a throwaway repo, oil buffers and start directories, recent files, terminal mode not leaking into oil, oil stale ids self-heal, oil markdown preview.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [ ] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [ ] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->
