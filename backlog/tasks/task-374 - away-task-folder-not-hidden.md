---
id: TASK-374
title: 'away: task in \nvimos-away-team\<username>\, not hidden'
status: In Progress
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
ordinal: 374000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

openspec change `away-win-task-scheduler`, task 1. Register the tick task
as `\nvimos-away-team\<username>\away-tick` without `-Hidden`. The live
task was already moved by hand on 2026-12-16; the code still uses
`\away-tick-<username>` and must catch up.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Register script: folder path, task name `away-tick`, no `-Hidden`
- [ ] #2 Status/info/disable/enable/drift checks find the new path first
- [ ] #3 Enable deletes a legacy `\away-tick-<username>` task after registering
- [ ] #4 `away-spec.md` updated (task name, settings list without -Hidden)
- [ ] #5 Tests on the generated scripts; no real task registered in tests
<!-- AC:END -->
