---
id: TASK-409
title: 'ops: verify cases for Settings search, page keys and the per-project rail'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 409000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-258, TASK-254, TASK-249.

Same method as TASK-407. Settings search has `verify-settings-search`; read it against the Verify boxes first. Page Up/Down keep the last row seen; the rail's order and hidden set are saved per project.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [ ] #2 new tests pass and analyze is clean
- [ ] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [ ] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->
