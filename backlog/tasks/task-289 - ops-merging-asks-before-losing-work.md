---
id: TASK-289
title: 'ops: merging asks before losing work'
status: Done
assignee: []
created_date: '2026-12-08'
labels:
  - ops
  - frontend
dependencies: []
ordinal: 289000
priority: high
---

## Description

Proposal `ops-ask-before-losing-work`, cases 1 to 3: a waiting merge (built), "Rebase and merge" over
an open merge, and the conflict view abandoning a merge by itself.

## Verify

Hands-on checks, kept apart from the build steps.

- [x] the scenarios of cases 1 to 3

Proven 2026-12-09 by widget and state tests on real git and real files (`test/losing_work_test.dart`,
`data_loss_test.dart`, `merge_dialogs_test.dart` in `nvimos/ops`, `c244ad2`), not in the real window.
"Restart" is a new session over the same folder, not a restarted app; the older-relay wording is
checked against a stand-in.
