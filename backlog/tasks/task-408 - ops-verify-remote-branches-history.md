---
id: TASK-408
title: 'ops: verify cases for remote branches in History (filter and fetch)'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 408000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-262, TASK-263.

Same method as TASK-407, for History: the remote filter and the fetch. Use a bare repo as the remote; fetch must be proved against it.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [ ] #2 new tests pass and analyze is clean
- [ ] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [ ] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->
