---
id: TASK-396
title: 'Ops: away-resume target and prompt'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 396000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): none (new).

Add the away resume contract to this repository: `make away-resume` (dry by default, `wet=1` runs the agent), `make away-remaining` (counts open, unblocked boxes in `away-tasks.md`), the prompt `away-prompt.md` and the task list `away-tasks.md`, in `mk/away.mk`. Based on the nvim config's target and `nvimos-away-team`'s loop-guard rules (report block, blocked boxes).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `away targets` in this folder lists away-resume and away-remaining
- [x] #2 a dry `make away-resume` prints the command and prompt and the remaining count
- [x] #3 the job is scheduled with `away add away-resume wet=1` and `away list .` shows it
- [x] #4 a blocked box (`(blocked: ...)`) is not counted
<!-- AC:END -->

## Notes

- 2026-12-19: jobs 3u (Ops) and xa (nvim config) scheduled with `away add away-resume wet=1 --timeout 3h`. away wants literal rules in the main Makefile. A check every 40 minutes (session cron) cancels a looping job. Status stays Needs Test: the first wet run is unproved.
