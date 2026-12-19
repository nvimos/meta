---
id: TASK-124
title: 'markdown conceal toggle'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - markdown
  - issue
  - project:nvim-config
dependencies: []
ordinal: 124000
---

## Description

markdown: show or hide markup through conceallevel; fix on save moved to a longer key. Commits: config 82cbc5d.

## Acceptance Criteria

- [x] #1 lua/genja/ext/md-conceal.lua: `<leader>tmc` toggles 0 and ON (2), F2 task `conceal cycle` 0 1 2 3
- [x] #2 plugin/md-fix.lua: `<leader>tm` -> `<leader>tmm`
- [x] #3 which-key group `<leader>tm`, cheatsheet, lua/genja/readme.md

## Verify

- [x] test: markdown file, `<leader>tmc` twice: markup shown, then hidden
- [x] test: `<F2>` > conceal cycle steps 0 1 2 3
- [x] test: `<leader>tmm` switches fix on save

## Notes

- 2026-12-19 run `20261219T122304Z` (TASK-399, branch `PR-tests-markdown`):
  `tests/md/test_md_ftplugin.lua` cases `conceal: <leader>tmc twice shows
  then hides markup` (conceallevel 2->0->2), `conceal: the <F2> item cycles
  0 1 2 3` (registry item + cycle), `<leader>tmm switches fix on save off
  and on`; `make D=md` 61 cases, Fails (0).
