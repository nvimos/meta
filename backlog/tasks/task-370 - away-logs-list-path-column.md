---
id: TASK-370
title: 'away logs -l: log path as last column'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
ordinal: 370000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-refine-output`, task 1. `away logs -l` prints
`logs dir: C:/Users/.../away/logs` and no per-row path. Add the log file
path as the last column, home shown as `~` (as `away info` does), and
drop the `logs dir:` line, which the column makes redundant.

```
id  start            age      bytes  dir               target       path
3g  2026-12-15-2102  26m ago  926011 nvimos-away-team  away-resume  ~/AppData/Local/away/logs/3g/20261215T210255.663Z.log
```

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `path` is the last column of `away logs -l`, home as `~`
- [ ] #2 No `logs dir:` line in `away logs -l` (both listings if it applies)
- [ ] #3 `away-spec.md` §3, help and CLAUDE.md log rules updated
- [ ] #4 Test checks the path column and the missing dir line
<!-- AC:END -->
