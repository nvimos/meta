---
id: TASK-426
title: 'vm verify: clean machine for real-UI tests'
status: To Do
assignee: []
created_date: '2026-12-21'
labels:
  - testing
  - verification
  - vm
milestone: Q1 2027
milestone_id: m-3
dependencies: []
ordinal: 426000
priority: medium
---

## Description

Review the direction in `openspec/changes/vm-verify/` in Q1 2027: a provider-agnostic
verify-runner that boots a golden VM, runs real-UI/interactive tests in an interactive session,
returns artifacts, and reverts the snapshot.
