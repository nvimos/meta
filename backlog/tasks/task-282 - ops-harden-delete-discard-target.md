---
id: TASK-282
title: 'ops: stronger delete target, capped discard snapshot'
status: To Do
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - safety
dependencies: []
ordinal: 282000
priority: low
---

## Description

From the merge review of 2026-12-08 (merge.md in nvimos/ops, branch PR-history-map); the user chose to take it up after the merge.

Consider a content hash (or file id) instead of size and time for the delete target; cap the size of the diff snapshot a discard keeps.
