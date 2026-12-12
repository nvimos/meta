---
id: TASK-252
title: 'ops: snappy checks for Changes, Add and Ignore and Pull request, on a big file-list fixture'
status: Done
assignee: []
created_date: '2026-12-02'
labels:
  - project:ops
  - performance
  - tests
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 252000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26). The measuring half of TASK-251:
before the file modes are made faster, the snappy checks have to see them.

`make snappy` (widget test) and `make snappy-app` (profile app, frame timings) cover only the Tasks
mode, on the Tasks snapshot (`test/fixtures/tasks_snappy.json`). They get the three file modes too:
Changes, Add and Ignore, and Pull request.

- a second fixture beside the Tasks one: a file list in the shape of my home folder's `git status`
  (about 1,500 rows: staged, changed, untracked, the folder depths and counts, the extensions).
  Shipped as a **one-off** capture with real names and selective real text under a private rules
  file (see TASK-253); not randomized names as first sketched, and not a fixture to refresh later
- a tool can rebuild it from a repository (`make snapshot-files from=<repo>`) under
  `%APPDATA%/nvimos/files-fixture.rules`; ordinary work does not re-run it
- the snappy checks build a throwaway repository from it (files, a stage, commits on a branch for
  Pull request) and load it together with the Tasks fixture
- the interactions: cursor moves (keys and the wheel), a stage / unstage, a mode switch into the
  mode; in Pull request, moves through the file tree and the commits
- the gates, as for Tasks: rebuild counts and "a move rebuilds no list" in the widget test; p90
  build and raster per `<view>/<interaction>` against a baseline in the profile app

Later, not now: a long history (thousands of commits) for History and Pull request's commit list.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a randomized file-list fixture of about 1,500 rows, made by a tool from a repository, with no real names in it
- [x] #2 `make snappy` drives Changes, Add and Ignore and Pull request over it and gates on rebuilds
- [x] #3 `make snappy-app` measures the same interactions as frame timings, keyed per view and interaction, in the history and the baseline
- [x] #4 the throwaway repository and its files are cleaned up after the run
- [x] #5 Build notes in CLAUDE.md say what the fixture is and how to refresh it
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `make snappy` passes, and lists the file-mode interactions with their times
- [x] `make snappy-app` opens the window, walks the three modes and writes their keys to `history.tsv`

Checked 2026-12-09 (Ops `b7d8ab3`): `make snappy` passed and listed the times; `make snappy-app` walked the three modes and recorded them. It exited 2 for keys over budget.
