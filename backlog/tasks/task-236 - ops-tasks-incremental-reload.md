---
id: TASK-236
title: 'ops Tasks: reload only the planning files that changed'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - performance
dependencies: []
ordinal: 236000
---

## Description

ops: a facet switch in the Tasks mode is slow, worst with a filter typed. The model is already in memory; the cost is the reload. In local mode nothing watches the planning folder (`../nvimos-meta` via `.nvimos`), while every index or ref change of the opened repo re-reads all ~717 planning files (`tasks.load` p95 38 s on 2026-11-28); the Neovim backend reloads everything on every hint too. Watch the planning folder, read only the paths that changed, keep the full load for opening, a tracking change and refresh by hand.

Change: `openspec/changes/ops-tasks-incremental-reload/`

## Acceptance Criteria

- [x] #1 the local backend watches the planning folders under the tracking root (Windows now, Linux later) behind `RepoBackend`
- [x] #2 a planning change reads and re-parses only the changed files
- [x] #3 an index or refs change reads no planning file; it refreshes the branches and ahead counts only
- [ ] #4 the Neovim backend uses the relay's paths the same way; hints without paths read no planning file (built on the Ops side, 2026-11-28; not tried against a real relay)
- [x] #5 a full load on opening, a tracking change, a watcher failure and refresh by hand (`r` and a button by the project name)
- [x] #6 a facet switch has a `tasks.go` span and a snappy check with a query typed

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] with a filter typed, clicking through the facets moves the list at once while an agent edits tasks
- [ ] saving one task file in Neovim updates its row without a spinner
