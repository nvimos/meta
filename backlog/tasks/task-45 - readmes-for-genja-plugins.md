---
id: TASK-45
title: 'readmes for genja plugins'
status: Done
assignee: []
created_date: '2026-11-10'
labels:
  - project:nvim-config
  - todo-2026-neovim011
  - release-v2026
dependencies: []
ordinal: 45000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

5. docs: READMEs for genja-ask, genja-claudefterm, genja-paste-ai (v2026 or later:...

From `todo-2026-neovim011.md`, section "release v2026".

## Progress

- 2026-12-15: audited the three plugin READMEs against the code and the plugin
  files (`genja-ask/init.lua` + backends, `genja-claudefterm/init.lua` + session,
  `genja-paste-ai/init.lua` + plugin): commands, keys, options and defaults match.
  Doc fixes in the plugin repos: `516b16d` (claudefterm README: root wording,
  initial terminal buffer name, `send(text, flags)`), `26cdbff` (paste-ai README:
  `:PasteSearch -save` alone); genja-ask README already matched (`35e38c9`).
- 2026-12-15: cheatsheet audited against `lua/genja/map-*.lua`,
  `lua/genja/map-plugin/*.lua` and `lua/genja/auto-alias.vim` in lane worktree
  `../nvim.ws/task-45` (branch `PR-task-45`, from `v2026` at `8121496`), commit
  `040fc1b`: added missing commands, keys and aliases (`:PwshFterm`,
  `<leader>mc`, `<C-\>`, `<leader>?`, `<leader>ttt`, `<leader>tth`,
  `<leader>tS`, `<leader>gcm`/`<leader>C`, `<leader>tPf`, `<leader>mxo`,
  `<leader>xe`, CodeCompanion, Harpoon, Laravel/neotest) and noted
  `:PasteSearch -save` alone. Docs only; no runtime tests.

## Original notes

```markdown
- [ ] 5. docs: READMEs for genja-ask, genja-claudefterm, genja-paste-ai (v2026 or later: open); cheatsheet current
```
