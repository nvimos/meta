---
id: TASK-400
title: 'nvim tests: gitsigns, diffview, oil, start dirs'
status: Needs Test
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
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T140136Z`, lane `tests-git-oil`, branch
  `PR-tests-git-oil`, worktree `../nvim.ws/tests-git-oil` from `v2026`
  `8121496`; commit `5c4bf67` (tests) and meta commit pending. Review
  `subq-savant-1.4-free` verdict fix first; all findings fixed in the amended
  commit (waits polled, `C.needs('git', ...)` skips, final newlines, unused
  requires removed, accurate commit message).
- Tests: `make D=git` -> 4 cases, Fails (0) Notes (0); `make D=oil` -> 2
  cases, Fails (0) Notes (0). New files: `tests/git/test_gitsigns.lua`,
  `tests/git/test_commit_popup.lua`, `tests/git/test_fsmonitor.lua`,
  `tests/oil/test_oil_basic.lua`.
- Proved boxes: TASK-104 Verify gitsigns off/toggle (test_gitsigns.lua),
  `<leader>mGc` bottom split with winbar key (test_commit_popup.lua),
  `:GitFsmonitorStop` prints `stopped <repo>` (test_fsmonitor.lua).
- Left open with reasons: TASK-104 commit draft reopen/keys, backend switching,
  fsmonitor scope/quit cleanup, all diffview boxes; TASK-105 oil change-jump,
  wrap, stale ids (self-heal not implemented, TASK-62); TASK-128 terminal leak
  and terminal-mode entry (need a running terminal); TASK-61 markdown preview
  (feature absent); TASK-62 stale-id self-heal (feature absent).
