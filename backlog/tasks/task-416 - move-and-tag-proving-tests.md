---
id: TASK-416
title: 'move and tag the proving tests the builders wrote'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 416000
---

## Description

Change: `release26-final-spring`. Plan: `doc-wip/exec-build-2026-12-19.md` in the Ops checkout (reviewed by oc3, beam-contributor, 2026-12-19: fix first, folded in).

The away builders (jobs 3u in Ops, xa in the nvim config) started before the verify suite
existed. After their runs end (the report block lists `branches:`), move the proving tests they
wrote into the suite: Ops `test/verify/verify_task_<n>_test.dart` with `@Tags(['verify'])`; nvim
`tests/verify/test_task<n>_<topic>.lua`. Tagging is an edit, not a move: one commit per branch.
Decide per test: regression check (keep, tag verify) or one-off (add `oneoff` and the retire line).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every proving test of TASK-397 to 412 is in the suite, tagged or grouped, in its branch
- [ ] #2 `make test-verify` (Ops) and `make G=verify` (nvim) pass on those branches
- [ ] #3 `make test` and the default nvim run no longer include them
- [ ] #4 each one-off has its retire line and is listed in the suite's README
<!-- AC:END -->
