---
id: TASK-368
title: 'away: drift checks between binary, task and job store'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 368000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 9, scenario 12, and the
"Drift" section. Rudimentary checks that the installed `away.exe`, the
registered task and the job store/logs agree; a warning line in
`away list` / `away info` when they do not. No fixed list yet: start
with task exe != this binary, version of the last tick != this binary,
store schema newer than this binary, leftover lock files of dead pids.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Checks run fast (no PowerShell on the list path)
- [x] #2 One warning line per drift found, none when all agree
- [x] #3 Sim scenario builds each drift and asserts the warning
- [x] #4 Proposal "Drift" section lists the checks implemented
<!-- AC:END -->
