---
id: TASK-91
title: 'trim f2 readmes'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 91000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

trim the F2 subsystem readmes

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: of the four F2 readmes, `lua/genja/f2/readme.resume-summary.2026-10-19.md` was a dated session handoff;
  it moved to `doc-wip/readme.f2-resume-summary.2026-10-19.md` (nvim branch `PR-release26-cleanup`, commit 1fbd87d).
  `readme.md` (68 lines), `readme.testing.md` and `readme.testing-manual.md` stay.

**Decision (review):** 2026-12-06: "trim" was read as "keep what documents the subsystem, move the dated note"; no
text was cut from the three that stay. Whether the manual-testing readme (80 lines) should shrink is left to you.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] the three F2 readmes that remain are the ones you want next to the code

## Original notes

```markdown
- [ ] trim the F2 subsystem readmes (2026-11-08)
```
