---
id: TASK-393
title: 'agent-harness: specify git isolation options as configuration'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - agents
  - harness
milestone: harness
milestone_id: m-1
priority: medium
ordinal: 393000
---

## Description

Change: agent-harness, 'Direction'. Spec only. Git isolation is a per-instance
setting with three options: one repo (main checkout), worktrees with
per-worktree hooks (extensions.worktreeConfig, core.hooksPath), clone per job.
Each has a use depending on taste and project type. See TASK-387.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The three options and their trade-offs are specified
- [ ] #2 Hook-bypass risk addressed for the worktree option
<!-- AC:END -->
