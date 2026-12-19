---
id: TASK-397
title: 'nvim tests: lint and diagnostics'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 397000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-101.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: nvim-lint linters (checkmake, gitleaks, vale, selene, markdownlint, golangci-lint, eslint, stylelint), the diagnostics limit of 3 per severity, aligned virtual text, the linter name in the error message.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T122304Z`, lane `tests-lint`, branch `PR-tests-lint`,
  worktree `../nvim.ws/tests-lint` from `v2026` `8121496`; commits `478bfba`
  (selene config fix), `5dd9985` (lint tests), `0e2c78d` (review fixes).
- Tests run in `tests/` of the lane worktree: `make D=lint` -> 3 cases,
  `Fails (0) and Notes (0)`; `make D=ui` -> 30 cases, `Fails (0) and Notes (1)`
  (existing which-key note: `<Space>w"` has no group). Fresh child per case,
  stopped in `post_once`; linter processes finish before the case returns.
- Source TASK-101 Verify boxes proved by headless tests:
  - `<F2>` show all, `<F2>` hide excess: back to 3 ->
    `tests/ui/test_diagnostics-limit.lua` cases `F2 source: show all while
    some are hidden, then hide excess` and `F2 hide excess: the global limit
    applies again, the item goes away`.
  - restart nvim, open the buffer that gave the warning, check `:messages`
    names the linter -> `tests/lint/test_lint.lua` case `exit-code warning:
    :messages names the linter, not cmd.exe`.
  - lint `lua/genja/init.lua`: no multiple_statements warning ->
    `tests/lint/test_lint.lua` case `selene: lua/genja/init.lua has no
    multiple_statements warning`. Real faults found and fixed in `478bfba`:
    `selene.toml` had invalid TOML (`mixed_table = allow` -> `"allow"`), and
    six inline `Safeload` callbacks in `init.lua` lacked the selene allow
    comment (selene reported 6 warnings; now 0 errors, 0 warnings).
  - a paragraph with several diagnostics shows them in one column;
    `vim.g.diag_align = false` -> `tests/ui/test_diag_align.lua` cases
    `align: marks in one paragraph share the column after its widest line`
    and `align: g:diag_align false puts marks at the line end`.
  - `<leader>ttt` in a file with diagnostics, twice ->
    `tests/lint/test_lint.lua` case `<leader>ttt: toggles all diagnostics
    twice in a buffer with diagnostics`.
- Left open in TASK-101, with the reason recorded there: upstream reports
  (external action), `:MasonToolsInstall`/`:ValeSync` sample checks and
  `:MasonUninstall checkmake` (change the machine; checkmake is not
  installed), revisit vint on Linux/WSL (needs Linux/WSL decision), find
  which file makes the named linter fail (no reproducible failing file on
  this machine).
- Review: `subq-savant-1.4-free` (run `20261219T122304Z`) found 9 items;
  fixed all in `0e2c78d` (skip without nvim-lint / off Windows, wait for
  nvim-lint's publish instead of a fixed sleep, validate selene config and
  tie nvim-lint codes to selene's JSON report, helpers in setup, shorter
  header, `_G.buf`). A second review attempt timed out after 600 s.
