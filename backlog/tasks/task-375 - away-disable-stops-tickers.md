---
id: TASK-375
title: 'away: disable stops tickers, not running targets'
status: Done
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
ordinal: 375000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

Project Director, 2026-12-16 (D60). `away disable` leaves a running
tick-all looping. It must stop the tickers without interrupting the run
in flight. Spec: `away-spec.md` sections 6 and 8.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Disable: live supervisor finishes its run, starts no other, exits
- [x] #2 Idle or hang-around supervisor exits at once; enable clears the request
- [x] #3 Manual `away run` unaffected; no job changed
- [x] #4 status/info: `disabled`, no next run, `ticker: stopping after <id> (pid)`
- [x] #5 Help and `--help` text updated; tests use seams, no real task
<!-- AC:END -->
