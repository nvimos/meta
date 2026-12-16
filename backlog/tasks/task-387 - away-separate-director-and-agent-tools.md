---
id: TASK-387
title: 'away: separate the Project Director''s tools from the agents'' tools'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 387000
---

## Description

Change: `away-loop-guard` (approved), "Task 387". Away agents need deny rules
(no tag, merge, push, branch delete, harness edits), but the Project Director
and the agents share one user and one set of configs (opencode, Claude, git
hooks). Restrictions must attach to the agent run that the harness starts, not to
the user, so the Project Director's own tools stay unrestricted.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Choose the option(s): named opencode agent, separate agent config file, per-job clone with git hooks, separate Windows user
- [ ] #2 An away agent run cannot tag, merge, push or delete branches; shown on a temp clone
- [ ] #3 The Project Director's own opencode, claude and git sessions are unchanged
- [ ] #4 The agent profile is written down in away-spec.md or the resume docs
<!-- AC:END -->
