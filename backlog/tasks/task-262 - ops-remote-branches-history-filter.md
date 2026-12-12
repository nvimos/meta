---
id: TASK-262
title: 'ops: History ref filter and labels for every remote'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - ui
  - history
dependencies:
  - TASK-259
  - TASK-260
ordinal: 262000
---

## Description

OpenSpec change `ops-remote-branches`, the History filter slice. The shared picker with ticks (no
fold: `origin/main` is tickable) chooses what the graph draws; the ticks are kept per repository
(TASK-260's helper). None ticked, or none of them present, is today's default (local branches plus
`origin/main` or `master`). A pruned ref's tick stays and draws again when the ref returns. The
graph names every remote's refs, not only `origin`'s.

Auto-fetch is TASK-263.

## Checks

- [ ] `graph(revs:)` from the ticks; the default recipe unchanged
- [ ] `--decorate-refs=refs/remotes` in place of `refs/remotes/origin`, LocalBackend and relay
- [ ] remote names into `graphLabels` and `HistoryGraph.build`: a remote tip is labelled with its
      remote and never drawn as a local band
- [ ] the filter: picker in tick mode, a key to open it (handler, `keyTable`, `PLAN.md`)
- [ ] tests: default recipe; two ticks draw only those; a non-origin label; two remotes on one
      commit; ticks round-trip per repo; a missing ticked ref falls back without an empty graph

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] History with no filter set looks as today
- [ ] tick `origin/main` and `m1/mac-run/main`: two lines and where they part; reopen the repo: the
      ticks are kept
- [ ] an `m1/…` branch name shows on its commit
