---
id: TASK-279
title: 'ops: git hooks notice once per repo, optional per-project hooks'
status: To Do
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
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
Default is untrusted: no trust prompt, hooks run only when turned on in Settings. A project is
tracked by directory and remotes, so a moved one is recognized. This changes a TASK-205 decision:
see the pushback and the open questions in the proposal before building; five are not decided.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 new wording, shown once per repository across restarts; returns when the record is removed
- [ ] #2 the state is in its own file, not in `state.json`
- [ ] #3 Settings: notice for new repositories, and the per-project hooks switch (off by default)
- [ ] #4 no trust prompt anywhere; a moved project is recognized by its remote, on any host
- [ ] #5 no credential from a remote URL is stored
- [ ] #6 (depends on recommendations, not decided) a changed or added hook turns hooks off; after a
  move they are only offered again
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] open a repository with hooks twice, with a restart between: one notice
- [ ] opt in, commit, see the hook run; opt out, see it skipped

## Notes

- 2026-12-19 (TASK-410, run 20261219T121849Z): both Verify boxes remain unchecked: the opt-in hooks feature is not built (`ops-hooks-opt-in` still has undecided questions; no `hooks.json`, Settings switch or opt-in code in `lib/`). Existing `test/git_hooks_test.dart` (5 passed) proves hooks are skipped and the notice shows once, not an opt-in test.
