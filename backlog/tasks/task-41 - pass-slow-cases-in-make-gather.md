---
id: TASK-41
title: 'pass slow cases in make gather'
status: In Progress
assignee: []
created_date: '2026-11-10'
labels:
  - project:nvim-config
  - todo-2026-neovim011
  - release-v2026
dependencies: []
ordinal: 41000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

1. `make gather` in tests/ passes, slow cases too

From `todo-2026-neovim011.md`, section "release v2026".

## Progress

- 2026-12-14: postponed to the final pre-release run (see milestone m-0 notes). Mason
  run done: golangci-lint and stylelint installed; drupal-check and eslint still missing.
  `make gather` gave 7 failures (2 missing linters, gopls attach, 2 overseer PENDING,
  2 startup-time over 1 s, 1 file-name completion); rerun needed.
- 2026-12-06: `make gather` (all 301 cases, slow ones included, ~4 min) on nvim branch `PR-release26-cleanup`: first run failed
  on 5 cases in 4 files (completion cmdline, comps011 x2, f2 scripts x2); rerun of the failed list leaves **one real failure**:
  `comps011 / mason: linters installed`: `drupal-check`, `eslint` and `stylelint` are not installed on this machine
  (the test says: `:MasonToolsInstall`). The f2 and completion failures did not repeat (f2 passes alone: 60/60);
  they look load-related, since other commands ran in parallel. `minuet: <M-y> completes the shebang` only notes that
  `/bin/sh` is used (a note, not a failure).

**Decision (review):** 2026-12-06: not changed the test or the config: the failing check is environment, not code. Run
`:MasonToolsInstall` once, then `make gather` again; if you would rather the test skip uninstalled linters on a machine
that does not have the languages on, say so.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `:MasonToolsInstall`, then `make gather` in `tests/` ends with `Fails (0)`

## Original notes

```markdown
- [ ] 1. `make gather` in tests/ passes, slow cases too
```
