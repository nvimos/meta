---
id: TASK-421
title: 'ops tests: silence tap() hit-test warnings unless a test fails'
status: To Do
assignee: []
created_date: '2026-12-20'
labels:
  - project:ops
  - testing
dependencies: []
ordinal: 421000
priority: medium
---

## Description

Change: `ops-optimized-tests`. Widget tests that call `tap()` on a widget whose center is off-screen
or obscured print a long hit-test warning, even when the test passes. The warning is noise in CI
output. Fix by either making the target hittable, or passing `warnIfMissed: false` where the tap
is intentional.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 no hit-test warning is printed by the suite on a passing run
- [ ] #2 tests that genuinely miss still fail loudly
<!-- AC:END -->

## Notes

Found in `test/debug_bar_test.dart` (ValueKey('box'), ValueKey('field')). Fixed locally with
`warnIfMissed: false`; the task tracks doing the same across the suite and deciding whether to
make those taps hittable instead.