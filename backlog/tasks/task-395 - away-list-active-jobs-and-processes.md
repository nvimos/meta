---
id: TASK-395
title: 'away: list active jobs and processes'
status: To Do
assignee: []
created_date: '2026-12-17'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 395000
---

## Description

Change: `away-active-processes` (openspec/changes/away-active-processes, draft).
Add a new command `away ps` that lists all active jobs and the processes they
have spawned, plus an optional `-k` flag that prints only platform-specific
kill commands, one per line (Windows `taskkill /T /F /PID <pid>`, Linux and
macOS `kill <pid>`). Current implementation only needs Windows process
discovery.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `away ps` lists active jobs and their spawned process trees
- [ ] #2 `away ps -k` prints one kill command per process with no extra text
- [ ] #3 Windows uses taskkill and Linux/macOS use kill
- [ ] #4 Spec, help, completion and tests cover the command
<!-- AC:END -->
