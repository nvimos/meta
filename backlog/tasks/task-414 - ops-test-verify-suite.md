---
id: TASK-414
title: 'ops: test-verify suite apart from make test'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 414000
---

## Description

Change: `release26-final-spring`. Plan: `doc-wip/exec-build-2026-12-19.md` in the Ops checkout (reviewed by oc3, beam-contributor, 2026-12-19: fix first, folded in).

Proving tests live in `test/verify/`, tagged `verify` (`@Tags(['verify'])` + `library;`); a
one-off also has `oneoff` and a first line `// retire: after <ymd>, <reason>`. `make test` and
`make test-fast` pass `--exclude-tags=verify`; `make test-verify` runs only the tag
(`oneoff=0`, `task=<n>`). Built by the main session at the user's request (the user asked for
a make target); commit 85219f9 on main.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `make test-verify` runs only `test/verify` (smoke test passed, 2026-12-19)
- [x] #2 `make test` leaves the tag out (checked with `--exclude-tags=verify` on the smoke file: not run)
- [x] #3 `test/verify_dir_tags_test.dart` fails on an untagged file or a one-off without its retire line (2 cases pass)
- [x] #4 `make analyze` clean; the run is recorded as a whole run, not partial (`tool/test.ps1`)
- [ ] #5 CI (`test.yml`) runs `make test` unchanged; whether it also runs `make test-verify` (weekly or before a release) is open
<!-- AC:END -->
