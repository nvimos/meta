---
id: TASK-227
title: 'ops pull request view: merged branches struck through in the head picker'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - backend
dependencies: []
ordinal: 227000
---

## Description

ops: the head picker of the Pull request view listed every branch alike, so it was not clear which pull
requests were already merged. A branch merged into the picked base now shows struck through and muted
in the head drop-down, with a tooltip saying so; it can still be picked. A first try at the indication
(asked for 2026-11-28); another look may follow once it has been used.

- merged: every commit of the branch is in base (`git for-each-ref --merged=<base>`); base itself and a
  branch at base's tip (nothing of its own yet) are not marked
- relay: `nvimos.git.merged(base)`, one git call per refresh; the local backend runs the same command
- the PR state loads the set on refresh; a backend without the call (an older relay) marks nothing

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a branch merged into base shows struck through in the head picker's list, with a tooltip "already merged into base"
- [x] #2 base, and a branch at base's tip, are not struck through
- [x] #3 both backends answer `merged(base)` (relay `nvimos.git.merged`, `LocalBackend.merged`)
- [x] #4 tests: `local_backend_test` (merged, left-behind, fresh branch), `rev_picker_test` (strike, tooltip, tooltip semantics)
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] in the app, Pull request view: open the head picker; the merged `task-*` branches show struck through, the open ones plain
- [ ] merge a branch into base, refresh: it becomes struck through
- [ ] with Neovim attached (relay) and in local mode, the same branches are struck
