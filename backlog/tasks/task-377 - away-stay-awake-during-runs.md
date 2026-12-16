---
id: TASK-377
title: 'away: hold stay-awake state during runs'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 377000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Spec: `away-spec.md` sec 7.4; decision D6. Gap found by the 2026-12-16 audit:
only `tool/probe/sleep` calls `SetThreadExecutionState`; no `internal/` code does.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A run sets ES_CONTINUOUS|ES_SYSTEM_REQUIRED for its duration
- [ ] #2 The state is cleared on every exit path (normal, kill, cancel)
- [ ] #3 Test uses a seam; no real power call in the default suite
<!-- AC:END -->
