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

- [x] History with no filter set looks as today
- [x] tick `origin/main` and `m1/mac-run/main`: two lines and where they part; reopen the repo: the
      ticks are kept
- [x] an `m1/…` branch name shows on its commit

## Notes

- 2026-12-19 (TASK-408, run 20261219T121849Z, branch `PR-verify-remote-branches`, commit `b0c0def`): real-window `tool/interactive/cases/verify-history-remote-filter.ps1` verified 4/4 in `results/verify/verify-remote-branches/report-9.md` (two bare remotes; default graph local only + first, not mac work; `b` dialog; ticked origin/main and m1/mac-run/main draw only those, chip "2 refs", labels include m1/mac-run/main and origin/main). Reopen/kept-per-repo proof: `test/history_refs_test.dart` (10 passed, `tool/test.ps1 --concurrency=1`) "two ticks draw only those lines, and where they part" and "two repos keep their own ticks, and a restart restores them". `test/history_view_test.dart` b/tick widget tests cover the same UI in widget form; `make analyze` clean.
