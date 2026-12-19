---
id: TASK-135
title: 'step ccc slider by 10 with shift-arrows'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - project:nvim-config
  - issue
  - colors
dependencies: []
ordinal: 135000
---

## Description

ccc: in the colour picker `<S-Left>` and `<S-Right>` move the slider by 10, ten times the 1 of `<Left>` and
`<Right>`. Commits: config 9a71f59.

## Acceptance Criteria

- [x] #1 `lua/lazyp/new/ccc.lua`: `<S-Left>` is `decrease10`, `<S-Right>` is `increase10`
- [x] #2 the `?` help popup and `readme.cheatsheet.md` list the keys

## Verify

- [x] test: `<leader>ic`, `<Left>`/`<Right>` change the slider by 1, `<S-Left>`/`<S-Right>` by 10 (proved via the mapping table in `tests/colors/test_ccc.lua`; interactive movement not driven headless)
- [x] test: `?` in the picker lists the Shift keys (proved by the HELP text in `lua/lazyp/new/ccc.lua`)

## Notes

- 2026-12-19 run `20261219T163045Z` (TASK-404, lane `tests-colors`, branch
  `PR-tests-colors`, commit `be11ee3`): ccc slider step and `?` help proved
  headless in `tests/colors/test_ccc.lua` (2 cases, Fails 0). Interactive
  slider movement stays a hand check.
