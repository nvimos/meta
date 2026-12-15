---
id: TASK-347
title: 'away list -v --id <id>: show only that job'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 347000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

`away list -v --id 6g` should list only the job with id `6g`, in verbose form,
instead of all jobs.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `away list -v --id 6g` prints only job 6g
- [x] #2 `--id` works without `-v` too
- [x] #3 Unknown id is an error with nonzero exit
- [x] #4 `away-spec.md` §3 and help text updated
<!-- AC:END -->
