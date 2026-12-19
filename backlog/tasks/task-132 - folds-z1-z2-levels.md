---
id: TASK-132
title: 'folds z1 z2 levels'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - project:nvim-config
  - issue
  - folds
dependencies: []
ordinal: 132000
---

## Description

folds: `z1` lowers and `z2` raises 'foldlevel' by one. Commits: config 24e73e2.

## Acceptance Criteria

- [x] #1 `lua/genja/map-zero.lua`: `z1` runs `zm`, `z2` runs `zr` (both take a count)
- [x] #2 `lua/genja/opt.lua`: `foldnestmax = 5` in the ui fold; only for foldmethod indent and syntax, not
  expr (markdown)

## Verify

- [x] test: `z1` closes one more fold level, `z2` opens one more, `3z2` opens three
- [ ] test: `z10<CR>` still sets the window height to 10 (it waits for `timeoutlen` after `z1`)

## Notes

- `foldnestmax` does nothing for markdown folds (treesitter expression). A custom `foldexpr` would cap the
  depth.
- 2026-12-19 run `20261219T122304Z` (TASK-399, branch `PR-tests-markdown`):
  `tests/md/test_md_folds_colors.lua` `folds: z1 closes one level, z2 opens
  one, 3z2 opens three` proves 2 -> 1 -> 2 -> 5 on a markdown heading file.
  Left open: `z10<CR>` headless probe with z1 mapped left the window height
  unchanged (20, not 10): z1 consumes the prefix and timeoutlen does not
  rescue the built-in command; needs a decision/fix.
