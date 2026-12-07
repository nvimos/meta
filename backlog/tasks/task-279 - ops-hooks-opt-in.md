---
id: TASK-279
title: 'ops: git hooks notice once per repo, optional per-project hooks'
status: To Do
assignee: []
created_date: '2026-12-07'
labels:
  - ops
  - security
  - settings
milestone: Q1 2027
milestone_id: m-3
dependencies: []
ordinal: 279000
---

## Description

OpenSpec change `ops-hooks-opt-in`. The notice reads "Git hooks skipped for security reasons", is
shown once per repository and recorded in its own state file (`%APPDATA%/nvimos/hooks.json`).
Settings gets a switch for showing it for new repositories and a per-project switch to run hooks.
Running hooks reverses a TASK-205 decision: see the pushback and open questions in the proposal
before building.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 new wording, shown once per repository across restarts; returns when the record is removed
- [ ] #2 the state is in its own file, not in `state.json`
- [ ] #3 Settings: notice for new repositories, and the per-project hooks switch (off by default)
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] open a repository with hooks twice, with a restart between: one notice
- [ ] opt in, commit, see the hook run; opt out, see it skipped
