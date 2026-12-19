---
id: TASK-123
title: 'name plugin windows in winbar'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - statusline
  - issue
  - project:nvim-config
dependencies: []
ordinal: 123000
---

## Description

winbar: plugin windows showed [Scratch] or internal buffer names. Commits: genja-statusline.nvim 8a797ad.

## Acceptance Criteria

- [x] #1 FT_LABELS in plug-wip/genja-statusline.nvim/lua/genja-statusline/winbar.lua: aerial, undotree, neotest, overseer, dap-ui, dap-view
- [x] #2 aerial shows `Outline: <file>` from b:source_buffer
- [x] #3 README.md winbar bullet

## Verify

- [x] test: `:AerialToggle`, switch files: winbar reads `Outline: <file>`
- [x] test: open undotree, a dap-ui session, the neotest summary: plain names

## Notes

- 2026-12-19 run `20261219T150644Z`, lane `tests-f2`, branch `PR-tests-f2`:
  label rendering proved by `tests/f2/test_winbar.lua` (render() for aerial,
  undotree, neotest-summary, dap-view). See TASK-402 notes.
