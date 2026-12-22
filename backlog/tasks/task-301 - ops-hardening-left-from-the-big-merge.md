---
id: TASK-301
title: 'ops: hardening left from the big merge (tests, info list, key allowlist)'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - testing
  - hardening
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 301000
priority: low
---

## Description

The merge review of 2026-12-08 noted follow-up work per branch that the merge itself didn't need
(the plan is kept beside the `auto-merge` proposal, `example-big-merge-2026-12-08.md`, "Improvement
notes" and "Improvements still to land"). This task collects what is still open on `main` as of
2026-12-09, each item on its own line below; they are independent and can land one at a time.

Not here:

- a content hash (or file id) for the delete target and a cap on the discard snapshot: TASK-282
- the shared modifier-key rule: TASK-300
- already done on `main`: CI runs one test file per thread (`PR-test-speed`); the real-window
  reset has a timeout with an error and its README says what the reset does not clear
  (`PR-interactive-reset`); a stash that cannot come back after a failed merge is named in the
  error (`local_merge_test`)

## Acceptance

- [x] safe merge: a test where an untracked file sits beside a rename but is not its target, and
      the merge is not refused (a false positive the preflight must not raise); the preflight
      stays read-only
- [x] safe holes: a test where `git stash create` itself fails, and a test of the merge actions in
      a repository with no first commit; the error text says what to do when the edits are left
      in the stash
- [x] proofs: the accepted analyzer infos are a list that can only shrink (a new info fails, a gone
      one is removed from the list), instead of `--no-fatal-infos` accepting every info
- [x] key catalog: the allowlist in `test/key_drift_test.dart` is shorter, or PLAN's Keys table is
      generated from `keyTable`, so Help and PLAN have one source
- [x] trim: a widget test for Settings' `_CheckLine` enabled and disabled (`onChanged: null`): the
      tooltip, the tap target including the label, the pointer cursor only when enabled
- [x] `make analyze` clean and the touched test files pass

## Notes

- 2026-12-22: built in Ops `5acc1bd`, `61a42bd`, `aa0f35f`, `ffd98d4`, `9b16db1`, `c8cd91a`. `test/local_merge_test.dart`
  passes (24 cases: the untracked file beside a rename, a failing `git stash create`, no first commit). Open: the checkbox
  line's test and `make analyze` are ticked when the release suite has run.
- Ops `da338b1`, 2026-12-22: `make analyze` clean; default suite 1,012 passed, integration and verify files 382 passed, 1 skipped (run in slices, one file at a time).
