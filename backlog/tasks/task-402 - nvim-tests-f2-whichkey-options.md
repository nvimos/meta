---
id: TASK-402
title: 'nvim tests: F2 menu, which-key, option toggles, winbar, Ops commands'
status: Needs Test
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
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T150644Z`, lane `tests-f2`, branch `PR-tests-f2`,
  worktree `../nvim.ws/tests-f2` from `v2026` `8121496`; commit `e4bc79f`
  (five new test files). Review attempted via `opencode-go/subq-savant-1.4-free`
  and `iceman-contributor-free`; both timed out/protocol-errored, so no
  reviewer findings were applied (recorded).
- Tests run in `tests/` of the lane worktree: `make D=f2` -> 73 cases,
  `Fails (0) and Notes (0)` (3 cases left out as slow, pre-existing); `make
  D=map-plugin` -> 14 cases, `Fails (0) and Notes (0)`. Fresh child per case,
  stopped in `post_once`; no fixture or process left behind.
- Source TASK-125 Verify boxes proved by headless tests:
  - `:Toggle wr<Tab>`, `:Toggle wrap`: notification `nowrap` / `wrap` ->
    `tests/f2/test_opt_cycle.lua` case `Toggle wrap: notification nowrap /
    wrap` (plus `Toggle completion: boolean option names starting with wr`).
  - `:Cycle conceallevel <Tab>` lists 0-3; `:Cycle signcolumn` steps through
    its values -> `tests/f2/test_opt_cycle.lua` cases `Cycle completion:
    conceallevel lists 0-3`, `Cycle conceallevel steps 0 -> 1`, `Cycle
    signcolumn: completion has 2+ values and steps`.
  - `:Cycle tabstop 2 4 8` repeated; `:Cycle statusline` warns ->
    `tests/f2/test_opt_cycle.lua` cases `Cycle tabstop 2 4 8 repeated` and
    `Cycle statusline warns: no values known`.
- Source TASK-129 Verify box proved:
  - without a build: "no build at ..." error ->
    `tests/f2/test_ops.lua` cases `Ops without a build: "no build at ..."
    error` and `Frontend without a build: "no build at ..." error`.
  Left open with reasons: fresh nvim `:Ops` "listening on 127.0.0.1:6666"
  and the app connects, and a second nvim listens on another port; both need
  the Ops desktop app build and a running GUI.
- Source TASK-123 Verify boxes:
  - `:AerialToggle`, switch files: winbar reads `Outline: <file>` ->
    `tests/f2/test_winbar.lua` case `FT_LABELS: aerial reads Outline: <file>`
    (render() exercised with a named source buffer).
  - open undotree, a dap-ui session, the neotest summary: plain names ->
    `tests/f2/test_winbar.lua` cases for undotree (`Undo tree`), neotest
    summary (`Tests`) and dap-view (`Debug`).
- Source TASK-108 Verify boxes:
  - `<leader>ts` twice -> `tests/map-plugin/test_map_zero.lua` case
    `<leader>ts toggles spelling twice`.
  - `:echo foo bar` then `<C-BS>` leaves `:echo foo ` -> mapping presence
    proved (`tests/map-plugin/test_map_zero.lua` case `cmdline <C-BS>
    deletes a word backwards`); typing it in the cmdline needs a real
    terminal.
  Left open with reasons: `<leader>ei` tab/cwd behaviour, right-click menu
  items/separators, quickfix/fold/menu clicks, `:Unsaved` row clicks, and
  right-click in markdown/oil/LSP/visual all need a real window and mouse.
- Source TASK-107 Verify boxes:
  - `make test D=f2` in `tests/` -> run in the lane: 73 cases, Fails (0).
  Left open with reasons: `<F2>` git add with `<M-a>` on modified/untracked
  files needs a temp git repo plus the telescope picker (not driven here);
  `<F2>` label column alignment, `:DevReloadF2`, `.ps1` run and markdown
  glow preview need a real buffer/window; callers adding their own groups is
  an unbuilt todo in `lua/genja/f2/groups.lua` (TASK-76).
- TASK-76, TASK-77, TASK-78 are todo-2027 items not built (F2 picker
  extraction, F2 git config action, improve F2 git add); all their boxes
  stay open. TASK-402 status set to Needs Test (only the user sets Done).
