---
id: TASK-237
title: 'ops: a failed archive restores the spec through the backend'
status: Done
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - tasks
dependencies:
  - TASK-232
ordinal: 237000
---

## Description

The archive fallback writes spec files through the backend, then checks the destination and puts the original bytes back through a path built on this machine. A Neovim in WSL, or a planning folder the backend can see and this process cannot, keeps the half-merged spec. The check and the undo go through the same backend. Proposal: `openspec/changes/ops-archive-restore-backend`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a failed spec write or move restores the original bytes through the backend
- [x] #2 a created spec is deleted through the backend, and an existing destination is noticed before any write
- [x] #3 a planning folder outside the repo root is the one restored
<!-- AC:END -->
