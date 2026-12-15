---
id: TASK-340
title: "bare away target listing: fix phantom targets and contract gaps"
status: Done
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-14'
dependencies: []
ordinal: 340000
priority: high
---

Written by: PM session (OpenCode), 2026-12-14

## Description

Three independent reviews (`review.bare-targets.subq.md`, `review.bare-targets.deepseek.md`,
`review.bare-targets.hy4.md`) agree bare `away` fails its contract.

- Blocker: phantom targets `agent`, `has`, `no`, `rule` parsed from the
  `$(error ... rule: ...)` line by `ruleTargets`; `make -pn` rejects them.
- Major: the bare listing does not use the shared target-check path (`CheckTarget`),
  so it prints targets admission would reject.
- Major: `away-resume` model/effort/max-runtime/`--timeout` extras in `bare.go` are not in
  `away-spec.md` §152 (contract mismatch/undocumented).
- Minors: `TargetKnobs` reads only Makefile (no includes), can emit empty knob name,
  20-char truncation undocumented, double-colon/slash targets dropped.
- Tests: toy fixture cannot catch directives/error lines; bare/admission sharing test
  needs an `$(error ...)` guard line.

Fix parser + listing + spec §152 + tests per the three reviews; no tests/vet run (paused),
go build/gofmt ok. Lane `PR-bare-targets-fix`, worktree
`../nvimos-away-team.ws/bare-targets-fix`.
