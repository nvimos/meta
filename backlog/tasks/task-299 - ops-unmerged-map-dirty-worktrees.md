---
id: TASK-299
title: 'ops: the Unmerged map shows work that is not committed in a worktree'
status: To Do
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - history
  - git
dependencies: []
ordinal: 299000
priority: medium
---

## Description

History's Unmerged map (the view bar's **Unmerged**, or `u`) shows the local branches not merged
into the current one. It reads commits only, as `git branch --no-merged` does. Work that sits
uncommitted in a worktree is on no branch, so the map can't see it: a branch whose commits are all
in `main` counts as merged and is left out, even when its worktree holds a day of work.

That nearly lost work on 2026-12-09. `PR-crawl-rules` was merged, so neither `git branch
--no-merged` nor the map listed it, but its worktree `nvimos-ops-crawl-rules` had seven changed files
on no branch (the `--crawl` output and the console exe). A cleanup of "merged worktrees" would have
removed it with `git worktree remove --force`; only a `git status` per worktree caught it.

The map should show such a branch and say why:

- a branch checked out in a worktree with uncommitted changes (staged, unstaged, or untracked
  files that are not ignored) gets a mark, with the count of changed files in its tooltip and the
  worktree's folder
- such a branch is on the map even when its commits are merged, under the branch it was merged into,
  so the merged-but-dirty case is visible; a merged branch with a clean worktree stays off the map, as
  now
- the noise a worktree's `pub get` leaves (`pubspec.lock`, `windows/flutter/generated_plugin*`,
  `.flutter_tool_state`) is not worth a mark in Ops' own repository; whether that list is per
  repository or a setting is open
- the cost stays with the map: `git worktree list --porcelain` and one `git status --porcelain` per
  worktree, only when the map loads or reloads (not on every git hint), in both backends
  (`RepoBackend`, the relay's Lua, `LocalBackend`)
- the main checkout counts too when it is not on the current branch (another branch checked out
  there with changes)

Context: the view bar's Graph and Unmerged buttons came first (ops `3b1427b`, 2026-12-09).

## Acceptance

- [ ] a branch whose worktree has uncommitted changes shows a mark on the map, merged or not; the
      tooltip names the worktree's folder and the number of changed files
- [ ] a merged branch with a clean worktree is not on the map; an unmerged one is, as before
- [ ] the worktree check runs only when the map loads; a test counts the git calls
- [ ] both backends answer the new query; an older relay without it shows the map without marks
- [ ] PLAN (`plan-md/history.md`) describes the mark

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] make a worktree for a merged branch, change a file in it, open History > Unmerged: the branch
      is there with the mark; revert the change, reload: it is gone
- [ ] the same with an unmerged branch: it was on the map before, now with the mark

## Notes

- 2026-12-10, verify run on Ops `dc0ea2c` (`results/verify/main-2026-12-10/report-1.md`):
  `verify-history-dirty-map` could not run, "the map never listed the dirty merged branch". The case
  is right; the feature is not built yet: `history_unmerged.dart` maps only branches not in the root,
  and no worktree state enters the map (DeepSeek's review found the same). The case stays as this
  task's acceptance check.
- 2026-12-19 (TASK-410, run 20261219T121849Z): both Verify boxes remain unchecked; feature still not built. Re-ran `verify-history-dirty-map` at `3df64a1` (`results/verify/verify-remote-branches/report-14.md`): could not run, "the map never listed the dirty merged branch"; `test/history_unmerged_test.dart` (6 passed) covers only branch ancestry, not dirty worktrees.
