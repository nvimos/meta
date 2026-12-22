---
id: TASK-270
title: 'ops: test that Help keyTable and PLAN Keys stay in sync'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
  - keys
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 270000
priority: high
---

## Description

Part of OpenSpec change `ops-maintainability`.

A new key today must land in the handler, Help `keyTable`, and PLAN `### Keys`. Add a test (and
optional `make key-drift`) that compares chords on both doc sides with an explicit alias map
(`M-]` ↔ `Alt+[]`, and similar). Fail when a chord exists on only one side. Do not parse every
`KeySequence` in v1. When TASK-268 moves Keys, retarget the PLAN path in the same commit as the
move.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a test fails if a PLAN Keys chord has no Help counterpart (after aliases)
- [x] #2 a test fails if a Help chord has no PLAN counterpart (after aliases)
- [ ] #3 alias map is documented in the test or a tiny helper; no silent ignore of real drift
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] temporarily drop one Help row in a worktree; the test names it
- [x] `make analyze` and the new test file pass on a clean tree

Checked 2026-12-09 (Ops `b7d8ab3`): analyze and `key_drift_test` pass. Checked 2026-12-14 (Ops `13e06bd`): dropped the Help row `b` in a worktree; `key_drift_test` failed naming `-b` under Global; restored, analyze clean and the test passed twice.

## Notes

- 2026-12-22: `plan-md/keys.md` is now generated from `keyTable` (Ops `9b16db1`, TASK-301) and `key_drift_test` fails when
  the two differ, so a chord on one side only cannot stay. No alias map is left to document (#3): the agent's
  interpretation is that #3 no longer applies; the user closes it.
