---
id: TASK-306
title: 'ops interactive: every run keeps its own report, result and pictures, numbered'
status: Needs Test
assignee: []
labels:
  - project:ops
  - testing
  - verification
milestone: release26
milestone_id: m-0
created_date: '2026-12-09'
dependencies: []
ordinal: 306000
priority: medium
---

## Description

The results of `make test-interactive` were named by the commit hash (`result-<hash>.json`) and the
report and pictures by nothing, so a later run replaced an earlier one. The user, 2026-12-09: for
now, append `-1`, `-2`, `-3` before the file extension, so that nothing is clobbered. The point at
this stage is to gather evidence of how the checks prove things (`verify-agent-work`); how to keep
results without piling them up is for later.

A run's number is one above the highest in `results/verify/`, read from the
`result-<hash>[-dirty]-<n>.json` files. Its files: `report-<n>.md`, `result-<hash>[-dirty]-<n>.json`,
and `<case>-<label>-<n>.png`. Files from before the numbering stay as they are. This replaces what
TASK-305 did (a run keeping the cases of the run before): a run's report holds only its own cases.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a run writes `report-<n>.md`, `result-<hash>[-dirty]-<n>.json` and pictures ending in `-<n>`
- [x] #2 the next number is one above the highest found; files without a number count as none, also a hash that is all digits
- [x] #3 nothing a run wrote is deleted by the next run
- [ ] #4 the README says how, and that how to keep results is for later (done); the plan for keeping
  them without piling up is made once the evidence is in
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] two runs of one case in a window: the second writes `-2` beside the first's `-1`, and the first's files are untouched
  - not run: the user asked, 2026-12-09, for no window runs for now. The numbering function was
    tried without a window (a folder with numbered, legacy and all-digit-hash names; an empty and a
    missing folder)

## Notes

- 2026-12-22: `verify-local-editor-missing` ran twice in the real window: pictures `-7` and `-11` stand side by side, with
  `report-7.md` and `report-11.md`. #4 stays open: how to keep results without piling up is the user's to plan.
