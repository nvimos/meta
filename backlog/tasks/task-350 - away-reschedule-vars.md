---
id: TASK-350
title: 'away reschedule <id> --vars: change the job vars'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 350000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

`away reschedule 6g --vars 'n=1 wet=1'` should modify job 6g and replace its
vars (`n=1` -> `n=1 wet=1`). Currently the vars are not changed.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `away reschedule <id> --vars '<k=v ...>'` replaces the stored vars
- [x] #2 `away list -t` shows the new vars afterwards; next run uses them
- [x] #3 Bad vars syntax is a usage error; job unchanged
- [x] #4 `away-spec.md` §3 and help text updated
<!-- AC:END -->
