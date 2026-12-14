---
id: TASK-343
title: 'local hidden write test: explicit skip off Windows'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:ops
  - 2027-q1
dependencies: []
ordinal: 343000
priority: low
---

## Description

Follow-up to TASK-245. The five tests in `test/local_hidden_write_test.dart` are Windows only
(Windows refuses `CREATE_ALWAYS` on a file that carries Hidden or System), and each returns early
when `!Platform.isWindows`. A test that returns early counts as passed, so CI reports a false green
for these cases on Linux and macOS.

Change the early returns to explicit `skip:` arguments on the tests, so the runner reports them as
skipped off Windows.

## Verify

- [ ] The CI run on Linux and macOS shows the tests of `test/local_hidden_write_test.dart` as
      skipped, not passed.
