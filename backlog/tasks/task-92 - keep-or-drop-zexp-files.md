---
id: TASK-92
title: 'keep or drop zexp files'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 92000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

experimental `zexp-*` files: keep, move or delete

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: kept all three (`zexp.lua` 397 lines, `zexp-cheatsheet-generate.lua`, `zexp-dump-env.lua`); the genja readme
  now lists all three (nvim branch `PR-release26-cleanup`, commit 21e74b8). Nothing loads them; they are run by hand
  (`:CheatsheetGenerate`, the env dump). `after/plugin` only mentions `zexp-nodejs-run.lua` in a pattern.

**Decision (review):** 2026-12-06: keep, not move or delete: they are experiments and tools of yours, and deleting
`zexp.lua` loses 397 lines of ideas. Say if you want them in an `archive/` folder.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `:CheatsheetGenerate` still works; decide whether `zexp.lua` should move to an archive

## Original notes

```markdown
- [ ] experimental `zexp-*` files: keep, move or delete (2026-11-08)
```
