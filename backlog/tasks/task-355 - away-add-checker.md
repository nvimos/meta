---
id: TASK-355
title: 'away add --checker <target>: status from a checker target'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 355000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

`away add [--checker <target>] <target> [VARS]` stores a checker target on the
job (new `Checker` field in internal/job, approved by the Project Director
2026-12-15). After a run, if the main target printed no valid status line
(`remaining work = yes|no [count=N]`), away runs the checker (same dir, same
vars) and uses its line. No valid line from either: job stays scheduled, log
`no-status-line`, never guess done.

At add (dry or wet): check the main target with `make -n` for a status-line
recipe; run the checker for real (read-only) and parse its line. Missing line
-> warning in add output, job record and log, for each target.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `--checker` stored, shown in `away list -v`/`--json`, completion, help, spec §3
- [ ] #2 Checker consulted only when the main target gives no valid status line
- [ ] #3 Neither valid -> stays scheduled, `no-status-line` logged
- [ ] #4 add warns per target when its status line is missing
- [ ] #5 Seam tests (fake make); one slow e2e with fakemake
<!-- AC:END -->
