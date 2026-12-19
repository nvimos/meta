---
id: TASK-404
title: 'nvim tests: color adjustments'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 404000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-110, TASK-135, TASK-138.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: color adjustment commands and their saved state, the ccc slider step (Shift+arrows steps 10), colorcolumn visibility. Assert highlight group values, not looks. Whether a color looks good stays a human check.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)

## Notes

- 2026-12-19 run `20261219T163045Z` (TASK-404, lane `tests-colors`, branch
  `PR-tests-colors`, commit `be11ee3`):
  - new area `tests/colors/`: `test_ccc.lua` (2 cases), `test_color_groups.lua`
    (2 cases). `make D=colors` -> 4 cases, Fails (0) Notes (0); `make slow
    D=colors` -> no case found slow.
  - proved headless:
    - TASK-135 Verify #1 (slider step 1 / 10) -> ccc spec maps `<Left>`/
      `<Right>` to `decrease1`/`increase1` and `<S-Left>`/`<S-Right>` to
      `decrease10`/`increase10`; same holds in `ccc.config.options.mappings`
      (`tests/colors/test_ccc.lua` `ccc: spec maps ...`)
    - TASK-135 Verify #2 (`?` lists the Shift keys) -> spec HELP text contains
      `<S-Left> <S-Right>` and `-10 / +10` (`tests/colors/test_ccc.lua`
      `ccc: ? help lists the Shift keys`)
    - TASK-138 Verify #2 (`:ReloadLuaGenja` twice, stripe does not change) ->
      `ColorColumn` (and `FoldColumn`, `Folded`, `GenjaDiagFloat`) equal before
      and after two reloads, no `reload aborted` (`tests/colors/
      test_color_groups.lua` `colors: ReloadLuaGenja twice does not drift ...`)
    - TASK-138 AC #1 (ColorColumn blend) -> `ColorColumn.bg` equals
      `shade(Normal bg, #303030, 25%)` = `#16191d` in this environment
      (Normal bg `#0d1117`); the AC's `#0c0c0c` assumed a `#000000` Normal
      bg (`tests/colors/test_color_groups.lua` `color: ColorColumn is the
      Normal bg blended 25% toward #303030`)
  - left open with reasons:
    - TASK-138 Verify #1 (markdown file colorcolumn=+1: stripe faint but
      visible) -> needs eyes; assertable only as a group value, not looks
    - TASK-110 Verify boxes (all hand/eyes color checks across search, oil,
      zen, aerial, telescope, messages, nvim-qt, markdown, diagnostics, winbar)
      -> visual; only ColorColumn/FoldColumn/Folded/GenjaDiagFloat group values
      and reload drift are assertable headless
  - review: subq-savant-1.4-free produced no usable verdict (file read errors);
    iceman-contributor-free protocol error; beam-contributor output truncated
    with no verdict/findings. No findings applied.
<!-- AC:END -->
