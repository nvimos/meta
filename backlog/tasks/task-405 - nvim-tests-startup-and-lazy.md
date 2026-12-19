---
id: TASK-405
title: 'nvim tests: startup time and lazy loading'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 405000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-113, TASK-96, TASK-213.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: plugins load lazily on their trigger, options are set late, startup time stays under the budget in TASK-96 (measure with `--startuptime`, report the number, gate on a generous limit). Extend `tests/startup`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T165320Z`, lane `tests-startup`, branch `PR-tests-startup`,
  worktree `../nvim.ws/tests-startup` from `v2026` `8121496`; commits `bb18edc`
  (tests), `2222123` (review fixes). Review `beam-contributor`: verdict fix
  first, 6 findings, all fixed in `2222123` (timing ran the installed config
  instead of the lane's, `eq` reasons passed as a bare string were ignored, a
  fixed sleep, a weak option check, an immediate-only LSP check, LSP children
  not stopped). `iceman-contributor-free` failed twice with a protocol error
  (`reasoning_details`).
- Tests in the lane: `make D=startup` -> 9 cases, `Fails (0) and Notes (2)`,
  three times in a row; `make slow D=startup` -> no case found slow.
- Startup medians after the review fixes (clean clone, limit 1000 ms kept),
  three runs in a row: no file 321, 379, 349 ms; a lua file 572, 597, 620 ms.
  The copy is now the config the timing runs, so a lane measures its own code.
- Proved headless by `tests/startup/test_lazy.lua` and `test_startup.lua`:
  - TASK-96 AC #2 (the startup test passes three times in a row) -> the three
    runs above.
  - TASK-213 Verify #3, lua half (server attaches to the first buffer) ->
    `lsp: the first lua file attaches lua_ls` (lua_ls attaches without `:e`);
    `lsp: an empty start sets up no server` proves nothing attaches before.
  - lazy loading: a cmd plugin waits for its command, a keys plugin for its
    key, VeryLazy plugins for VeryLazy; opt.lua and opt-listchars values are
    final after startup.
- Left open with reasons (in the source task notes): TASK-96 AC #1 (analysis,
  numbers below, not a test); TASK-213 #5/#6 (the user runs
  `make startup-jitprof-plugins N=5` on both branches), Verify #1
  (`G=mason` fails one case: drupal-check and eslint not executable, fixed on
  unmerged `PR-task-41` `b8d9c8e`), Verify #2 (on `v2026` mason still loads at
  VeryLazy: 27 ms median in jitprof; needs `PR-comps-startup-cost`), Verify #3
  php half (phpactor runs in WSL here), Verify #4 (needs removing an installed
  server); TASK-113 Verify boxes outside the startup area (reload, map-plugin,
  ui) or needing another nvim version (0.11).
