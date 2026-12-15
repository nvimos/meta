---
id: TASK-365
title: 'away: heal a scheduled task that still runs the removed launcher'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
ordinal: 365000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

Seen 2026-12-15: after TASK-342 removed `away-tick-hidden.exe`, the
registered task still ran it. Every run failed with 0x80070002 (file not
found) from about 20:30 to 22:00, so no ticks ran. `away info` said
"task enabled" and never flagged it. `away enable` fixed it by hand.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `make install` re-registers a task whose action is a legacy launcher
- [ ] #2 `away info` flags an action exe that does not exist
- [ ] #3 `away info` shows the task's last result when it is nonzero
- [ ] #4 Re-register keeps the configured interval (enable used 15m, config says 5)
<!-- AC:END -->
