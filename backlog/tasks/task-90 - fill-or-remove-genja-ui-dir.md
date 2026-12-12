---
id: TASK-90
title: 'fill or remove genja ui dir'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 90000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

give the empty `lua/genja/ui` directory real code or remove it

- check: gui-func-state lives in lua/genja/ui/gui-func-state/, so it may not be empty any more

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: no change needed: `lua/genja/ui/` is no longer empty. It holds `gui-func-state/` (init.lua, tests, Makefile),
  required as `genja.ui.gui-func-state` by `popup.lua`, `map-plugin/neovim-gui-shim.lua` and `map-plugin/zenmode.lua`.

**Decision (review):** 2026-12-06: kept as is; the directory has a purpose now, so neither "fill" nor "remove" applies.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] agree that `lua/genja/ui/` stays (close the task)

## Original notes

```markdown
- [ ] give the empty `lua/genja/ui` directory real code or remove it (2026-11-08)
  - check: gui-func-state lives in lua/genja/ui/gui-func-state/, so it may not be empty any more
```
