---
id: TASK-376
title: 'away: stall a job after 3 stall ticks'
status: Done
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
ordinal: 376000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

Project Director, 2026-12-16 (D61, supersedes D38). Job 3g looped with 564
stall ticks because the stall needed identical run output. Spec:
`away-spec.md` section 6.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 3 stall ticks mark the job `stalled`, reason `no-progress`
- [x] #2 Output-hash detector removed; cap-loop unchanged
- [x] #3 `resume` and re-add reset stall ticks to 0
- [x] #4 Test: differing output with a constant count stalls after 3 ticks
<!-- AC:END -->
