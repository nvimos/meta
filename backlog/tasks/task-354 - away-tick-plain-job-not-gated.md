---
id: TASK-354
title: 'away tick-all: plain job never reaches the idle gate next to a --ui job'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 354000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

Found by the TASK-353 verifier (2026-12-15, branch PR-hook-ui-only, temp
LOCALAPPDATA). Two jobs in one folder: `quick` (id 21, plain) and `uiquick`
(id 66, `--ui`), both `Start-Sleep 5`. `away tick-all`, with
AWAY_FAKE_IDLE=1 and without, logged `gate_idle` and ran only id 66. Id 21
got no gate event and no run, and no log line says why it was skipped.

Expected: pickable() returns jobs in id order, so 21 is gated (and run)
first. Unknown whether this exists on main or comes from TASK-353.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Reproduce on main and on PR-hook-ui-only; state which has it
- [ ] #2 Root cause named; every skipped job logs a reason line
- [ ] #3 Plain and --ui jobs in one folder both run in one tick-all (fake idle)
- [ ] #4 Regression test via seams
<!-- AC:END -->
