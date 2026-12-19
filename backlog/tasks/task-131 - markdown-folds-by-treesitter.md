---
id: TASK-131
title: 'markdown folds by treesitter'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - project:nvim-config
  - issue
  - markdown
dependencies: []
ordinal: 131000
---

## Description

markdown: every markdown buffer folds by headings through treesitter, the closed fold shows its first line
without a line count, 'conceallevel' starts at 2. Commits: config fd5c309.

## Acceptance Criteria

- [x] #1 `after/ftplugin/markdown.lua`: foldmethod expr, `vim.treesitter.foldexpr()`, foldlevel 3
- [x] #2 `lua/genja/ext/md-foldtext.lua`: 'foldtext' with the first line and its treesitter highlights, no count
  (this nvim has no `vim.treesitter.foldtext`)
- [x] #3 `after/ftplugin/markdown.vim`: `conceallevel=2` instead of 1
- [x] #4 `lua/genja/readme.md`: line for `ext/md-foldtext.lua`

## Verify

- [x] test: open a markdown file with `##` and `###` headings, `zc` on a heading: the closed line shows the
  heading text, coloured, no "N lines"
- [x] test: `:set foldlevel?` is 3 and folds deeper than level 3 start closed
- [ ] test: `:set conceallevel?` is 2 and backticks are hidden
- [x] test: inline `**bold**` or code in a heading: the closed line shows it without errors in `:messages`

## Notes

- 2026-12-19 run `20261219T122304Z` (TASK-399, branch `PR-tests-markdown`):
  `tests/md/test_md_folds_colors.lua` `folds: markdown options, nesting, zc
  fold text coloured without line count` proves options (foldmethod expr,
  foldlevel 3, foldcolumn auto:9, conceallevel 2), levels/closed from row 4,
  zc text "## H2" coloured chunks and no line count; `folds: inline bold and
  code in a closed heading show without errors` proves the inline case.
  `make D=md` 61 cases, Fails (0).
- Left open: conceallevel 2 is asserted; whether backticks are visually
  hidden is a rendered-screen check.
