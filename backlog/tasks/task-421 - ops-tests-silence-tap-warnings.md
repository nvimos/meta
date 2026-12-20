---
id: TASK-421
title: 'ops tests: silence tap() hit-test warnings unless a test fails'
status: Needs Test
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
- [x] #1 no hit-test warning is printed by the suite on a passing run
- [x] #2 tests that genuinely miss still fail loudly
<!-- AC:END -->

## Notes

Found in `test/debug_bar_test.dart` (ValueKey('box'), ValueKey('field')). Fixed locally with
`warnIfMissed: false`; the task tracks doing the same across the suite and deciding whether to
make those taps hittable instead.

### Away run 20261220T111727Z: `PR-tap-warnings` (aba4b67)

Status `Needs Test`: both ACs are proved; the user decides `Done`.

- #1: the full suite ran with `WidgetController.hitTestWarningShouldBeFatal = true` set in
  `test/flutter_test_config.dart`: 1343 passed, 1 skipped, 2 failed, and the log holds no
  hit-test warning line. Both failures were `remote_checkout_test` "the fast-forward bar…"
  (a 30 s timeout, then a null text) while another suite ran on the machine; the file alone
  passes 11/11, so they are load flakes, not this change. Log
  `doc-wip/away-runs/20261220T111727Z.full-suite-2.log`.
- #2: the flag makes a genuine miss fail: a scratch test tapping a covered widget failed with
  "Finder specifies a widget that would not receive pointer events", then was deleted. Log
  `doc-wip/away-runs/20261220T111727Z.fatal-tap-check.log`.
- The two debug-bar taps are hittable now (the key is on the `GestureDetector`, not its
  non-hit-testable `SizedBox` child) instead of silenced; the one deliberate off-target tap
  (`check_items_test` "step two", a numbered step that must not tick a row) keeps
  `warnIfMissed: false`, with a comment saying why.
- `make analyze` clean. Branch `PR-tap-warnings` is left for the user to merge.