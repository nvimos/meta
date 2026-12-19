---
id: TASK-138
title: 'adjust colorcolumn visibility'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - project:nvim-config
  - issue
  - colors
dependencies: []
ordinal: 138000
---

## Description

colors: the textwidth/colorcolumn stripe is barely visible. Commits: config dc8b9a8.

## Acceptance Criteria

- [x] #1 `lua/genja/hilite.lua`: `color_column` blends the `Normal` background 25% towards the colorscheme's
  gray `#303030` (result `#0c0c0c`), at startup and on `ColorScheme`

## Verify

- [ ] test: markdown file (`colorcolumn=+1`): the stripe is faint but visible (needs eyes; group value and reload drift are proved headless)
- [x] test: `:ReloadLuaGenja` twice: the stripe does not change (proved by `tests/colors/test_color_groups.lua`)

## Notes

- 2026-12-19 run `20261219T163045Z` (TASK-404, lane `tests-colors`, branch
  `PR-tests-colors`, commit `be11ee3`): ColorColumn blend and reload drift
  proved headless in `tests/colors/test_color_groups.lua` (2 cases, Fails 0).
  Actual ColorColumn bg is `#16191d` (Normal bg `#0d1117` blended 25% toward
  `#303030`); AC #1's `#0c0c0c` assumed a `#000000` Normal bg.

## Notes

- `COLORCOLUMN_BLEND` 15 makes it nearly invisible, 40 a faint stripe.
