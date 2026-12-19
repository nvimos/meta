---
id: TASK-23
title: 'golang full support'
status: Needs Test
assignee: []
created_date: '2026-11-05'
labels:
  - project:nvim-config
  - todo-ideas
  - ideas-october
  - todo-2026-neovim011
  - release-v2026
dependencies: []
ordinal: 23000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

Go project out of the box, same feel as PHP

- have: gopls (plug-wip/genja-completion011.nvim/lua/genja/lang/go.lua: go.work roots, organize imports + format on save,
  code lenses on `<leader>cl`), go.nvim with dap (lua/lazyp/langs/go.lua), treesitter go
- gaps (from a grep, not tested): golangci-lint not in lua/genja/ext/lint.lua; treesitter gomod/gosum/gotmpl;
  templ, sql, proto, Dockerfile parsers; tests through neotest-golang or go.nvim (decide one)
      .golangci.*file, sample examples/go/.golangci.toml (e7bad3d); neotest-golang, go.nvim's :GoTest* kept (1037aa2)
      sql on PR-langs, dockerfile on PR-wsl-docker; untested

From `todo-ideas.md`, section "ideas october".
- v2026 release checklist item 13 (was TASK-53): Go gaps: golangci-lint, gomod/gotmpl parsers, one test runner

- Guides (how it works, how to try it):
  - `backlog/docs/doc-57 - guide-lint-go-js-css.md`: golangci-lint, eslint, stylelint (2026-11-05)
  - `backlog/docs/doc-58 - guide-neotest-golang.md`: Go tests through neotest (2026-11-05)
  - `backlog/docs/doc-59 - guide-parsers-web-go.md`: Treesitter parsers for PHP-project web files and Go (2026-11-05)
  - `backlog/docs/doc-62 - guide-go-parsers.md`: Go: treesitter parsers templ and proto (2026-11-10)

## Acceptance Criteria

- [x] #1 parsers templ, sql, proto, dockerfile: templ and proto in load-treesitter.lua (2026-11-10);

## Verify

Hands-on checks, kept apart from the build steps.

- [x] auto-todo 2026-11-05 (untested): parsers gomod gosum gotmpl (9a8aa25); golangci-lint only with a
- [ ] try it by hand (marked untested in the notes)

## Original notes

```markdown
- [ ] Go project out of the box, same feel as PHP (after PHP, 2026-11-05)
  - have: gopls (plug-wip/genja-completion011.nvim/lua/genja/lang/go.lua: go.work roots, organize imports + format on save,
    code lenses on `<leader>cl`), go.nvim with dap (lua/lazyp/langs/go.lua), treesitter go
  - gaps (from a grep, not tested): golangci-lint not in lua/genja/ext/lint.lua; treesitter gomod/gosum/gotmpl;
    templ, sql, proto, Dockerfile parsers; tests through neotest-golang or go.nvim (decide one)
  - [x] auto-todo 2026-11-05 (untested): parsers gomod gosum gotmpl (9a8aa25); golangci-lint only with a
        .golangci.*file, sample examples/go/.golangci.toml (e7bad3d); neotest-golang, go.nvim's :GoTest* kept (1037aa2)
  - [x] parsers templ, sql, proto, dockerfile: templ and proto in load-treesitter.lua (2026-11-10);
        sql on PR-langs, dockerfile on PR-wsl-docker; untested
```

## Notes

- 2026-12-19 run `20261219T122304Z` (TASK-398): Verify box `try it by hand`
  left open; it needs a real Go project and a hands-on check, not a headless
  test.
