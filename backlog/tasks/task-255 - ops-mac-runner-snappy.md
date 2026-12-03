---
id: TASK-255
title: 'ops: bootstrap the Mac runner and run the snappy checks there'
status: To Do
assignee: []
created_date: '2026-12-03'
labels:
  - ops
  - tooling
  - macos
milestone: harness
milestone_id: m-1
dependencies: []
ordinal: 255000
---

## Description

Part of the OpenSpec change `ops-mac-runner` (milestone harness).

A script in `tool/mac/` sets up `~/ts` on the Mac (`ssh m1`) from nothing: the bare `ops.git` cloned
over HTTPS from GitHub, a worktree `ops`, the relay, Flutter 3.50.0 and Neovim under `~/ts/tools`.
The Windows checkout gets the remote `m1`. `make mac-snappy` pushes the branch, checks it out on the
Mac and runs the two snappy widget tests there.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `make mac-bootstrap` sets up a Mac with only git and Xcode; a second run does nothing
- [ ] #2 `~/ts/ops.git` is bare with `origin` on GitHub over HTTPS; `~/ts/ops` is its worktree
- [ ] #3 the Windows checkout has the remote `m1` (`m1:ts/ops.git`)
- [ ] #4 `make mac-snappy` pushes the branch and runs the snappy tests on the Mac; its exit code is theirs
- [ ] #5 the Makefile's help lists the targets; CLAUDE.md says how the Mac is used
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `ssh m1 rm -rf ~/ts`, then `make mac-bootstrap`: it all comes back
- [ ] `make mac-snappy` on a branch: the tables print here, my window stays free
