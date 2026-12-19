---
id: TASK-96
title: 'startup below 1 s'
status: To Do
assignee: []
created_date: '2026-11-10'
labels:
  - project:nvim-config
  - performance
dependencies: []
ordinal: 96000
---

## Description

The startup test (`make test D=startup`, a Lua file) failed at 01:15 on 2026-11-10: 1.04-1.47 s, limit 1 s.
It passed at 00:50. `nvim --startuptime`: lazy-plug-spec ~300 ms self, opening buffers ~380 ms.
The new svelte/astro/angular parsers cost at most ~50 ms in a quick comparison; the rest is noise or older.

## Acceptance Criteria

- [ ] #1 find what grew (lazy spec count, treesitter install list, FileType handlers)
- [x] #2 `make test D=startup` passes three times in a row

## Notes

- 2026-12-19 run `20261219T165320Z` (TASK-405, lane `tests-startup`, branch
  `PR-tests-startup`, commits `bb18edc`, `2222123`): `make D=startup` in the
  lane passed three times in a row after the review fixes (9 cases, Fails 0):
  no-file median 321, 379, 349 ms; lua-file median 572, 597, 620 ms; limit
  1000 ms kept.
- #1 stays open: the numbers, not a test. `make startup-jitprof-plugins N=5` in
  the main checkout, median ms per owner: load-treesitter.lua 308 (self 251 at
  line 36), lazy-plug-spec.lua 90, genja-completion011 77, blink.cmp 66,
  ecolog.lua 58, lazy.nvim 53, mason.nvim 27, telescope.nvim 26. The treesitter
  loader is the largest item by far; the rest is small and spread out.
