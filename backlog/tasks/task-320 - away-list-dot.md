---
id: TASK-320
title: 'away list . shows only the jobs of this folder'
status: Needs Test
assignee: []
labels:
  - project:away
  - cli
created_date: '2026-12-13'
dependencies: [TASK-316]
ordinal: 320000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

`away list .` lists the jobs whose folder is the current one, in all state groups (running,
scheduled, failed and the rest). It combines with `-v`, `--json` and a state filter
(`away list . failed`). Matching is on the exact folder, not subfolders. Spec section 3 and the
help change in the same commit.

## Verify

- [ ] in a project folder, `away list .` shows only that project's jobs
- [ ] in a folder without jobs it says there are none

## Change

`openspec/changes/away-list-here/`
