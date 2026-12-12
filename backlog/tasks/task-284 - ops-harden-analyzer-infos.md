---
id: TASK-284
title: 'ops: accepted analyzer infos may only shrink'
status: To Do
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - maintainability
dependencies: []
ordinal: 284000
priority: low
---

## Description

From the merge review of 2026-12-08 (merge.md in nvimos/ops, branch PR-history-map); the user chose to take it up after the merge.

make verify-maintain passes any info today; accept only the known ones, and let that list only get shorter.
