---
id: TASK-364
title: 'away scenario sim: dead run auto-detected, job marked failed'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 364000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 6. Seen live 2026-12-15: job 3g
(`away-resume`) showed "running" with no `away.exe` alive; its 19:29 run log
had no footer. The run died and nothing cleared the marker.

Scenario 9: a run dies mid-recipe (process killed, no log footer). The next
`away list` or tick must detect it (recorded pid gone or reused, no footer)
and mark the job failed, not leave it "running".

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sim kills a run mid-recipe; next tick marks the job failed
- [ ] #2 `away list` shows failed (not running) without a tick
- [ ] #3 Run log gets a footer or note saying the run died
- [ ] #4 A reused pid is not mistaken for the live run
- [ ] #5 If detection is missing in code, fix it in the same lane
<!-- AC:END -->
