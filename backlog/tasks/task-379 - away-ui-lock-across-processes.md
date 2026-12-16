---
id: TASK-379
title: 'away: take ui.lock for UI jobs across processes'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 379000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Spec: `away-spec.md` sec 13 Q9. Gap found by the 2026-12-16 audit: no non-test
code calls `AcquireLock("ui")`. Runs take only the per-folder lock
(`internal/cli/run.go:155-167`, `internal/tick/tick.go:574`). A manual run in
another folder can overlap a UI job.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every UI job run (manual or tick) holds `ui.lock`
- [ ] #2 A second UI job in another folder waits or is skipped with a log line
- [ ] #3 Test with two processes against one store: no overlap of UI runs
<!-- AC:END -->
