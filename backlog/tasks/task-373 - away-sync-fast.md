---
id: TASK-373
title: 'away-sync: one backlog pass instead of per-change scans (hang fix)'
status: In Progress
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
ordinal: 373000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

`make away-sync` takes minutes and hangs under `timeout` ("Error 3840" is
make reporting the kill). `tool/away-sync.sh` lines 64-80
(`change_in_active_task`) loops over all ~322 backlog files per open
`away-*` change, spawning grep/awk per file (~70 ms each in Git Bash).

Fix: one awk pass collects the change names referenced by open
`project:away` tasks in active milestones; the check becomes a lookup.
Add `</dev/null` to the backlog/openspec tool calls; wrap the Makefile
call in `timeout 300`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `make away-sync` finishes in under ~20 s on the real meta repo
- [ ] #2 Same lines added as before (compare output on a copy)
- [ ] #3 A stall fails after the timeout instead of hanging
<!-- AC:END -->
