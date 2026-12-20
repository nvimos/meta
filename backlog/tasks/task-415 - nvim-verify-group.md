---
id: TASK-415
title: 'nvim config: verify group in tests/'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 415000
---

## Description

Change: `release26-final-spring`. Plan: `doc-wip/exec-build-2026-12-19.md` in the Ops checkout (reviewed by oc3, beam-contributor, 2026-12-19: fix first, folded in).

Flat `tests/verify/test_*.lua`; `make G=verify` or `make D=verify` runs it; `make gather` includes
it; the default, `fast`, `slow` and every other group leave it out (`tests/helpers/timing.lua`
`keep()`). Built by the main session in lane `../nvim.ws/verify-suite`, branch
`PR-verify-suite`, commit 5a441ea. **Not merged**: the user merges PR branches by hand.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `make G=verify` and `make D=verify` run the smoke test (1 case, 0 fails)
- [x] #2 `make plan` lists no verify case in the default and the `lint` group; `G=gather` lists it (0 / 0 / 1)
- [x] #3 `PR-verify-suite` merged into `v2026` (by the user)
<!-- AC:END -->
