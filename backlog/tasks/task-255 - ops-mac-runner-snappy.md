---
id: TASK-255
title: 'ops: bootstrap the Mac runner and run the snappy checks there'
status: Done
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - tooling
  - macos
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 255000
priority: low
---

## Description

Part of the OpenSpec change `ops-mac-runner` (milestone release26).

A script in `tool/mac/` sets up the Mac (`ssh m1`) from nothing: under `~/ts` the bare `ops.git`
cloned over HTTPS from GitHub, a worktree `ops`, the relay; under `~/tools` Flutter 3.50.0 and
Neovim. The Windows checkout gets the remote `m1`. `make mac-snappy` pushes `HEAD` (with `dirty=1`
the uncommitted changes too, as a temporary commit on a scratch ref), checks it out on the Mac, runs
the two snappy widget tests there, prints the result and saves it to `out/mac/`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `make mac-bootstrap` sets up a Mac with only git and Xcode; a second run does nothing
- [x] #2 `~/ts/ops.git` is bare with `origin` on GitHub over HTTPS; `~/ts/ops` is its worktree
- [x] #3 the Windows checkout has the remote `m1` (`m1:ts/ops.git`)
- [x] #4 `make mac-snappy` pushes the branch and runs the snappy tests on the Mac; its exit code is theirs
- [x] #6 `dirty=1` runs the uncommitted changes without touching the checkout or the index; the output is saved in `out/mac/`
- [x] #5 the Makefile's help lists the targets; CLAUDE.md says how the Mac is used
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `ssh m1 rm -rf ~/ts`, then `make mac-bootstrap`: it all comes back
- [ ] `make mac-snappy` on a branch: the tables print here, my window stays free

## Notes

- 2026-12-14: closed as not applicable, by decision of the project owner: the Mac is gone (since
  2026-12-10), so the Mac runner and its two hands-on Verify checks cannot be run. Both Verify
  boxes are Mac-only and were left unchanged (unchecked, not verified); the acceptance boxes were
  already checked and were not re-verified here.

## Closed

- Closed 2026-12-19: not tested, because there is no Mac available now (the user, 2026-12-19). Reopen when a Mac is back.
- The open boxes above were not proved and stay unticked.
