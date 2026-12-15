---
id: TASK-328
title: 'away: stacked help, -h / -hh / -hhh'
status: Needs Test
assignee: []
labels:
  - project:away
  - cli
created_date: '2026-12-13'
dependencies: []
ordinal: 328000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

`away -h` shows the bare bones, `-hh` the other commands, `-hhh` everything. `away schedule -h`
opens one section, `-hh` documents it fully.

Built with passing tests, uncommitted. Left: commit on a `PR-` branch, cross-model review, a
separate verifier, merge, `make install`.

Done (2026-12-13): merged as `70b4154` on `PR-stacked-help` (review
muse-ember VERDICT merge, 0 blockers; verifier flint PASS 7/7; gofmt
minor fixed `6627c41`); installed `v1.0.0-dev-g70b4154`. Four edge-form
help minors from the review are grouped as a follow-up task in
`nvimos-away-team/away-tasks.md`. Remaining Verify item for the owner:
whether the section names feel right.

## Verify

- [ ] `away -h` fits on one small screen and is enough to get started
- [ ] `away -hh` and `away -hhh` each add something useful, and no section repeats
- [ ] `away schedule -h` shows only that section, `-hh` explains every flag
- [ ] the section names feel right

## Change

`openspec/changes/away-stacked-help/`
