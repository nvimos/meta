---
id: TASK-372
title: 'away tail: follow the latest run log'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
ordinal: 372000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-refine-output`. New command `away tail` that follows
(streams as it grows, like `tail -f`) a run log:

```
usage: away tail          latest log of any job
       away tail <id>     latest log of that job
       away tail .        latest log of the job in this folder
```

- No argument: the newest run log across all jobs.
- `.` resolves like the other commands (exact folder); more than one job
  there is a usage error that lists the ids.
- Prints the log path (home as `~`) on stderr first, then the content.
- Stops on Ctrl+C, or when the run's footer is written.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `away tail`, `away tail <id>`, `away tail .` pick the right log
- [ ] #2 Follows new output until the footer or Ctrl+C
- [ ] #3 Unknown id or no log: clear message, nonzero exit
- [ ] #4 `away-spec.md` §3, help levels, completion updated
- [ ] #5 Tests with a temp LOCALAPPDATA and a growing log file
<!-- AC:END -->
