---
id: TASK-378
title: 'away: capture PATH and resolved make at add'
status: Done
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 378000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Spec: `away-spec.md` sec 5; decision D7. Gap found by the 2026-12-16 audit:
`internal/job/job.go:75` `EnvRef` is never filled; `internal/tick/tick.go:853`
says so. Only the run-log header records a make path.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `add` stores PATH and the resolved make path in `EnvRef`
- [x] #2 MAKEFLAGS, MFLAGS and MAKELEVEL are stripped before storing
- [x] #3 A tick run uses the stored PATH and make path
- [x] #4 Test: a job added with one PATH runs with it after PATH changes
<!-- AC:END -->
