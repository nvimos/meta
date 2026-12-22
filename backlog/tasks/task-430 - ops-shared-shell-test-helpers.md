---
id: TASK-430
title: 'tests: one set of shell helpers'
status: Needs Test
assignee: []
created_date: '2026-12-22'
labels:
  - ops
  - maintainability
dependencies: []
ordinal: 430000
priority: medium
---

## Description

Change: `ops-recent-work-cleanup`.

`help_key_test`, `mode_focus_test`, `modifier_keys_test` and `shell_reset_test` each hold a copy of
the same `settle`, and the first three of the same `mount`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 one support file holds them; the copies are gone
- [x] #2 the four files pass with the same number of cases
<!-- AC:END -->

## Notes

- 2026-12-22: Ops `80fb7de`: `test/support/shell.dart`; the four files pass.
