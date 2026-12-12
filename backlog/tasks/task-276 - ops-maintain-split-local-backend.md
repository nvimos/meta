---
id: TASK-276
title: 'ops: split LocalBackend by domain behind one public class'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - project:backend
milestone: release26
milestone_id: m-0
dependencies:
  - TASK-271
ordinal: 276000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`. Prefer after TASK-271 parity so splits do not
hide skew.

`local_backend.dart` is about 1,085 lines. Move git status/diff, ignore, merge, jobs, planning,
and files into `lib/local/` delegates. `LocalBackend` remains the type `Session` constructs.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `LocalBackend` public surface unchanged
- [ ] #2 local backend tests and parity still pass
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] local mode: status, diff, stage, ignore edit still work on a throwaway repo

Checked 2026-12-09 (Ops `b7d8ab3`): existing widget and state tests, 110 passing together; not a click-through of the app.
