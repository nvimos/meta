---
id: TASK-87
title: 'drop map-jolemak'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 87000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

delete or fill the zero-byte `lua/genja/map-jolemak.lua` stub

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: `lua/genja/map-jolemak.lua` (0 bytes, no `Safeload`, no `require`) removed in nvim branch
  `PR-release26-cleanup` (commit 5b2731e); the two docs that listed it (CLAUDE.md, `lua/genja/readme.md`) updated.

**Decision (review):** 2026-12-06: dropped rather than filled; the jolemak layout quirks already live in
`map-zero.lua` and `map-oil.lua` beside the keys they affect. Restorable from git.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] nvim starts with no error; the keymaps behave as before

## Original notes

```markdown
- [ ] delete or fill the zero-byte `lua/genja/map-jolemak.lua` stub (2026-11-08)
```

## Notes

- 2026-12-22: the startup tests and the default run of the test folders pass on `PR-release26-integration` (one completion
  case failed once, then passed twice); whether the keymaps behave as before is for the user.
