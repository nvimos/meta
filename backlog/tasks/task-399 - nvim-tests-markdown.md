---
id: TASK-399
title: 'nvim tests: markdown editing, conceal, folds, colors'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 399000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-103, TASK-124, TASK-131, TASK-132, TASK-133, TASK-137.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: markdown editing mappings, the conceal toggle, treesitter folds, z1/z2 fold levels, heading/code/fold colors (highlight groups), the fold column. Extend `tests/md`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T122304Z`, lane `tests-markdown`, branch
  `PR-tests-markdown`, worktree `../nvim.ws/tests-markdown` from `v2026`
  `8121496`; commits `5c21319` (fix `]j` count), `6d876b3` (tests),
  `6b38f5f` (review fixes).
- Tests: `make D=md` in `tests/` -> 61 cases, `Fails (0) and Notes (0)`.
  New files `tests/md/test_md_ftplugin.lua` and
  `tests/md/test_md_folds_colors.lua`; existing `test_md_wrap.lua` and
  `test_md_links.lua` cited for their boxes. Temp dirs cleaned after each
  case; child/client stopped.
- Real fault found and fixed in `5c21319`: `after/ftplugin/markdown.vim`
  `s:JumpBox` ran `normal! m'` before `range(v:count1)`, resetting the count,
  so `3]j` jumped once; count captured first, test now proves 3]j to line 5.
- Proved boxes: see source task notes. Left open: TASK-103 box 2 (Linux
  terminal/$TERMINAL), box 4 (ft setting suggestions: user decision), box 8
  (markdownlint MD007 indent observation: needs decision); TASK-131 box 3
  (conceallevel 2 asserted; rendered backtick hiding needs a screen check);
  TASK-132 box 2 (`z10<CR>` with z1 mapped left window height unchanged in
  a headless probe: z1 consumes the prefix; box's timeoutlen claim did not
  hold; needs decision/fix); TASK-133 box 5 (nvim here is 0.12.6, has no
  `vim.diagnostic._float`, so the diag-float wrapper is intentionally
  inactive), box 6 (hint sp #707070 and hover float untouched asserted;
  completion float and dimmer-than-before need UI/visual check).
- Review `beam-contributor` verdict fix first: fixed all three findings in
  `6b38f5f` (fresh-config code foldcolumn case, poll md-fix status mark,
  delete C.TMP dir after each ftplugin case).
