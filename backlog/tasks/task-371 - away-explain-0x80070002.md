---
id: TASK-371
title: 'away: explain 0x80070002 (file not found); code table setup'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
ordinal: 371000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-explain-codes`, task 1. First code, and the table
plus lookup the later code tasks reuse.

Seen 2026-12-15: after TASK-342 removed `away-tick-hidden.exe`, the
registered task still ran it. Every run failed with 0x80070002 (file not
found) from about 20:30 to 22:00, so no ticks ran. `away info` said
"task enabled" and never flagged it. `away enable` fixed it by hand.

0x80070002 = HRESULT_FROM_WIN32(ERROR_FILE_NOT_FOUND = 2); Task Scheduler
shows it as the signed int -2147024894. Suggested text: "file not found:
the task's program does not exist; run `away enable` to re-register".

The builder decides placement (see proposal "Open").

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One lookup maps signed, unsigned hex and Win32 forms of the code
- [ ] #2 `away info` shows the explanation next to a nonzero task result
- [ ] #3 Same explanation wherever the code appears (list -v, logs, away.log)
- [ ] #4 Unknown codes print unchanged, HRESULTs also in hex
- [ ] #5 Table-driven test; adding a code is one table row
<!-- AC:END -->
