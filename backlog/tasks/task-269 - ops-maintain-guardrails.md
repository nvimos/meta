---
id: TASK-269
title: 'ops: maintainability guardrails — file budget, catch audit, bugs.md status'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 269000
priority: high
---

## Description

Part of OpenSpec change `ops-maintainability`.

Name the oversized Dart files that must not keep growing (`add_ignore_view`, `local_backend`,
`changes_view`, `workspace`, `changes` state, `shell`, and the next tier). Put the rule in
`CLAUDE.md`: new code for those areas goes in a sibling file. Audit bare `catch (_)` under `lib/`
and fix only swallows that hide a failed load or user action. Give every open item in `bugs.md` a
clear Status line.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `CLAUDE.md` lists the giants and the sibling-file rule
- [ ] #2 catch audit done; hiding load/action failures fixed or filed
- [ ] #3 each `bugs.md` item has Status: open, fixed-unverified, or closed
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] open `CLAUDE.md` and find the budget list in under a minute
- [x] skim `bugs.md`: every section ends with a status

Checked 2026-12-09 (Ops `b7d8ab3`): the budget list is in `CLAUDE.md` under UI code; each section of `bugs.md` ends with a status.
