---
id: TASK-93
title: 'merge or remove alternate readmes'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 93000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

alternate readmes and `do.not.readme.md`: merge or remove

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: `do.not.readme.md` had already moved to `doc-wip/` (commit 8121496). The two root readmes,
  `readme.cheatsheet.md` and `readme.add-a-language.md`, stay: CLAUDE.md names the cheatsheet as the one place for keys
  and `readme.md` links to it. Nothing to merge or remove.

**Decision (review):** 2026-12-06: left both alternate readmes in place instead of merging them into `readme.md`; they
have different jobs (reference keys, how-to) and the README is meant to stay short.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] agree that the root keeps `readme.md`, `readme.cheatsheet.md`, `readme.add-a-language.md`, `install.md`

## Original notes

```markdown
- [ ] alternate readmes and `do.not.readme.md`: merge or remove (2026-11-08)
```
