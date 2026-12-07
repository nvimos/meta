---
id: TASK-245
title: 'ops: decide which Windows-only tests are needed on macOS and Linux'
status: In Progress
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - ci
dependencies: []
ordinal: 245000
priority: medium
milestone: release26
milestone_id: m-0
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: the multiplatform CI (`release-force.yml`, tests on Windows, Linux, Apple silicon and Intel Macs) showed
tests written around Windows paths and Windows program names (`C:/repo`, `D:/notes`, `//host/share`,
`nvim.exe`). They are skipped off Windows for now, each with a reason naming this task. For every one,
decide whether the behavior exists on macOS and Linux too:

- yes: write the test with the host's own paths and program names, and remove the skip
- no (a Windows concept, such as a network share path or a batch file run by `cmd.exe`): keep the skip, say why in the test

The app code follows the same rule (PLAN.md, platform handling): no hardcoded Windows paths or
program names; the program lookup detects the OS.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every skip that names TASK-245 is either removed or has a one-line reason it is Windows only
- [ ] #2 the tests that stay run green on all four CI runners
<!-- AC:END -->

## What was built

2026-12-04, ops branch `PR-cross-platform-tests` (`8ecf011`, not merged, not pushed). Nine skips:

- run everywhere now, paths written for the host (`onHost`, `exeName` in `test/support/temp_dirs.dart`):
  the followed-link Run button and the absolute link (`link_security_test`, `preview_test`),
  `NVIMOS_BACKEND` first (`nvim_launcher_test`), New Neovim per directory, Start Neovim in a
  console and a refused start (`shell_launcher_test`); `skipOffWindows` is gone
- Windows only, with the reason in the file: shares and drive letters of pictures
  (`picture_sources_test`, `preview_pictures_test`: `//host/share` signs in on Windows and is a plain
  path elsewhere) and the planted programs (`path_lookup_test`: only Windows takes a bare name from
  the working folder); the scheme refusals, web pictures and the macOS/Linux PATH rules in those
  files run on any host
- checked on Windows only (85 tests of the 7 files); #2 waits for a CI run on the four runners, which
  needs a push
