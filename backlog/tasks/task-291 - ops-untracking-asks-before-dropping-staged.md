---
id: TASK-291
title: 'ops: untracking asks before dropping staged work'
status: Done
assignee: []
created_date: '2026-12-08'
labels:
  - ops
  - frontend
dependencies: []
ordinal: 291000
priority: high
---

## Description

Proposal `ops-ask-before-losing-work`, case 7. Built and merged.

## Verify

Hands-on checks, kept apart from the build steps.

- [x] the scenarios of case 7

Verified 2026-12-09 by a verify run with real keys, local backend, Ops `2464a78`
(`results/verify/result-2464a78.json`): the question names the file, Enter and Esc change nothing,
confirming untracks and leaves the file on disk. "Staged and then deleted", "Nothing would be lost"
and "Staged again while the question is open" were not run in the window; they rest on the real-git
tests.
