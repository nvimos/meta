---
id: TASK-250
title: 'ops: the repository watcher skips what git ignores; History reloads only when history moved'
status: Done
assignee: []
created_date: '2026-12-02'
labels:
  - project:ops
  - performance
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 250000
---

## Description

ops: with my home folder open (a dotfiles repository whose `.gitignore` drops `AppData/` and most
else), History's refresh indicator spins every couple of seconds and the app feels heavy. Every write
anywhere under the folder, ignored or not, reloads History, Pull request, Changes and Tasks.

Part of the OpenSpec change `ops-polish-2026` (milestone release26); the findings and the plan are in
its proposal, section TASK-250.

- `LocalBackend.watch` makes `RepoWatcher(root)` without its `ignored` callback, so only the fixed
  build folders are skipped
- every flush bumps `Session.gitChanged`, and History and Pull request reload the log on it although
  a working-tree write never changes the log

PLAN.md (the watcher, History) describes it in the same commit as the code.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 History and Pull request reload on a ref or index change, not on a working-tree write
- [x] #2 a write in a folder git ignores raises no event; a write in a tracked or untracked, not ignored file still does
- [x] #3 the ignore check is cached (no git call per event) and follows an edited `.gitignore`
- [x] #4 a burst of only ignored or quiet paths raises nothing
- [x] #5 tests drive the watcher with ignored and plain paths, and History with a paths-only event
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] open the home folder, stay in History for a minute: the refresh indicator stays still
- [x] edit a tracked file there: Changes shows it, History doesn't reload (Changes caught up only once the Ops window got focus, 2026-12-02; status on home takes ~3 s)
- [x] commit in a terminal: History shows the new commit
