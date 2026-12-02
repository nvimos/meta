---
id: TASK-249
title: 'ops: a per-project rail arrangement, ticked in Settings'
status: In Progress
assignee: []
created_date: '2026-12-02'
labels:
  - ops
  - frontend
dependencies: []
ordinal: 249000
---

## Description

ops: Settings gets a checkbox, **Track the rail arrangement for this project separately**. Ticked,
the rail's order and hidden modes are saved per project (keyed by the repository path of the Active
Directory) instead of app-wide, so a project without OpenSpec or Backlog.md can hide Tasks without
hiding it everywhere. Proposal: `openspec/changes/ops-rail-per-project/proposal.md`.

Follows the OpenSpec change `ops-rail-order` (TASK-200), which made the rail's order and hidden set
the user's.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the checkbox in Settings, beside Reset the rail; off by default; disabled without a project
- [ ] #2 ticked: the project's arrangement starts as a copy of the app-wide one, and drags and hides change only it
- [ ] #3 another project shows its own arrangement if it has one, else the app-wide one
- [ ] #4 unticked: the project's arrangement is dropped and the app-wide one shows
- [ ] #5 the project arrangement gets the same repair as the app-wide one; Reset the rail resets the one shown
- [ ] #6 tests drive RailState through two projects and the app-wide arrangement; PLAN.md describes it
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] tick the box in one project, hide Tasks: another project still shows Tasks
- [ ] reopen the first project: Tasks is still hidden there
- [ ] untick the box: Tasks is back, the app-wide order shows
