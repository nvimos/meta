---
id: TASK-395
title: 'away: list active jobs and processes'
status: Needs Test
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
- [x] #1 `away ps` lists active jobs and their spawned process trees
- [x] #2 `away ps -k` prints one kill command per process with no extra text
- [x] #3 Windows uses taskkill and Linux/macOS use kill
- [x] #4 Spec, help, completion and tests cover the command
<!-- AC:END -->

## Notes

- Away `3ce41b7`, 2026-12-22: `go vet` and the whole `go test ./...` pass (26 packages). The proposal's header still says "open proposal, not approved"; the task was in
  release26, so it was built. Approval of the proposal is the Project Director's.
- Tried live on Windows in a separate state folder: a job showed make, sh and ping as a tree, `-k`
  printed one `taskkill` line per process, and the list was empty after the stop. On Linux and
  macOS only the parser and the command text are tested.
