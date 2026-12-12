---
id: TASK-271
title: 'ops: widen local_backend_parity for high-traffic git ops'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - project:backend
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 271000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`.

`local_backend_parity_test` is thin beside `LocalBackend`. Add cases for status shape, one diff
path, stage/unstage file, ignore read, and planning paths. Prefer one op per commit. Compare
normalized structures, not brittle full strings.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 parity covers status, diff (one form), stage/unstage file, ignore read, planning paths
- [ ] #2 a deliberate LocalBackend skew fails the matching case
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `flutter test test/local_backend_parity_test.dart` green with Neovim available for the nvim side

Checked 2026-12-09 (Ops `b7d8ab3`): `local_backend_parity_test` passed with Neovim.
