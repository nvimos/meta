---
id: TASK-285
title: 'ops: leftover temp folder check apart from the cleanup'
status: To Do
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - tests
dependencies: []
ordinal: 285000
priority: low
---

## Description

From the merge review of 2026-12-08 (merge.md in nvimos/ops, branch PR-history-map); the user chose to take it up after the merge.

The check for temp folders left behind should not depend on the cleanup that ends git processes. Also find why some git processes started by the code under test never finish.
