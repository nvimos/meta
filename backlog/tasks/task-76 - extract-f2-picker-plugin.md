---
id: TASK-76
title: 'extract f2 picker plugin'
status: To Do
assignee: []
created_date: '2026-11-09'
labels:
  - project:nvim-config
  - todo-2027
  - f2-plugin
dependencies: []
ordinal: 76000
---

## Description

extract the F2 context picker into its own plugin, e.g. plug-wip/genja-eff-two.nvim

- name: `genja-f2.nvim` would match the lua/genja/f2 folder and module names
- survey first: commander.nvim, legendary.nvim (launchers, probably not context pickers)
- step 1, in the config: `f2.add_source(mod)`, plain explicit registration, replacing the hardcoded `sources` list in init.lua
- step 2: generic sources move with the plugin: make, scripts, git (oil add), adhoc
- sources tied to this config stay and register themselves: diag, msgs, lsp, lookup, claude, gui
- group names: lua/genja/f2/groups.lua; callers need a way to add their own (todo in that file)
- costs
  - changes across plugin and config are two commits
  - tests/f2 moves with it, or runs from the config's test Makefile
  - `DevReloadF2` reaches into genja-finder.telemap

From `todo-2027.md`, section "f2 plugin".

## Notes

- 2026-12-19 run `20261219T150644Z`, lane `tests-f2`: TASK-76 is a
  todo-2027 extraction not built in this run; its boxes stay open. See
  TASK-402 notes.

## Original notes

```markdown
- [ ] extract the F2 context picker into its own plugin, e.g. plug-wip/genja-eff-two.nvim (2026-11-09)
  - name: `genja-f2.nvim` would match the lua/genja/f2 folder and module names
  - survey first: commander.nvim, legendary.nvim (launchers, probably not context pickers)
  - step 1, in the config: `f2.add_source(mod)`, plain explicit registration, replacing the hardcoded `sources` list in init.lua
  - step 2: generic sources move with the plugin: make, scripts, git (oil add), adhoc
  - sources tied to this config stay and register themselves: diag, msgs, lsp, lookup, claude, gui
  - group names: lua/genja/f2/groups.lua; callers need a way to add their own (todo in that file)
  - costs
    - changes across plugin and config are two commits
    - tests/f2 moves with it, or runs from the config's test Makefile
    - `DevReloadF2` reaches into genja-finder.telemap
```
