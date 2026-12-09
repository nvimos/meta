---
id: TASK-290
title: 'ops: switching branches asks before overwriting'
status: Done
assignee: []
created_date: '2026-12-08'
labels:
  - ops
  - frontend
dependencies: []
ordinal: 290000
priority: high
---

## Description

Proposal `ops-ask-before-losing-work`, cases 4 to 6: Checkout and discard (built), fast-forward, and
a switch with a clean tree.

## Verify

Hands-on checks, kept apart from the build steps.

- [x] case 4: switch with changes and an untracked file the target has
- [x] case 5: fast-forward with an ignored file that upstream tracks — widget tests on real git,
  2026-12-09 (`test/losing_files_test.dart`), not the real window
- [x] case 6: switch with a clean tree and an ignored file the target tracks (lasting check)

Cases 4 and 6 verified 2026-12-09 by a verify run with real keys, local backend, Ops `2464a78`
(`results/verify/result-2464a78.json`): the question names the files, Cancel has the keys, and Enter
changes nothing. The run did not press the buttons that go ahead.
