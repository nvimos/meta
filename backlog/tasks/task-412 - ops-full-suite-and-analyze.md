---
id: TASK-412
title: 'ops: full suite and analyze before release'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 412000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): none (release gate).

Run `make analyze` and the full suite once, with timeouts (25 minutes at most; one file at a time with `tool/test.ps1` if the full run is too slow). Rerun any failing file alone before calling it a regression (see CLAUDE.md, Running tests). Check the count of `nvimos_*` folders in %TEMP% before and after. Fix real regressions in a lane worktree; record flaky ones.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `make analyze` passes
- [ ] #2 the suite result is recorded: files, failures, each failure rerun alone
- [ ] #3 the temp folder count is the same before and after
<!-- AC:END -->
