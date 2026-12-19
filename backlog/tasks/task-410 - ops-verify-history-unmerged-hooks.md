---
id: TASK-410
title: 'ops: verify cases for the History stack view, the unmerged map and hooks opt-in'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 410000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-190, TASK-299, TASK-279.

Same method as TASK-407. `verify-history-dirty-map` exists: read it against TASK-299 first. Hooks opt-in (TASK-279): a repository's hooks run only after the user opts in; prove it with a test that makes a hook write a file.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [ ] #2 new tests pass and analyze is clean
- [ ] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [ ] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->
