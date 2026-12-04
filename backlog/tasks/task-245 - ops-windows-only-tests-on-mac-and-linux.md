---
id: TASK-245
title: 'ops: decide which Windows-only tests are needed on macOS and Linux'
status: To Do
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - ci
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 245000
priority: low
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
- [ ] #1 every skip that names TASK-245 is either removed or has a one-line reason it is Windows only
- [ ] #2 the tests that stay run green on all four CI runners
<!-- AC:END -->
