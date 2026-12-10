# Tasks

Proposal: `ops-merge-finish-split`. Backlog: TASK-308.

## 1. Decide

- [ ] 1.1 Back into <head>: fast-forward, the fixes only, or rebase head instead
- [ ] 1.2 the temp layout of the merge worktrees
- [ ] 1.3 where the buttons sit (conflict view, Pull request)

## 2. Backends

- [ ] 2.1 local: split `MergeBeside.finish` into commit (with `merge/<head>`) and merge into base;
  Finish stays as the two in a row
- [ ] 2.2 merge into base refuses when base moved, naming the new commits; Rebase replays
  `merge/<head>` onto the new base (`--rebase-merges`, `rerere`)
- [ ] 2.3 back into head, as decided in 1.1
- [ ] 2.4 `waiting` finds a committed merge by `merge/<head>`, with commits on top
- [ ] 2.5 abort of a committed merge removes the branch too, after asking
- [ ] 2.6 the relay (`nvimos/merge.lua`) the same, committed there; an older relay offers Finish
  alone

## 3. UI and settings

- [ ] 3.1 conflict view: Commit beside Finish; after the commit, Merge into <base> and Back into
  <head>
- [ ] 3.2 Pull request: the same while a `merge/<head>` waits for the pair
- [ ] 3.3 the waiting dialog names the branch and the commits on top
- [ ] 3.4 Settings: "Merge worktrees", in the temp folder (default) or beside the main checkout
- [ ] 3.5 plan: `plan-md/pull-request.md` (the merge worktree, the conflict view),
  `plan-md/settings.md`; the rule against merging base into a branch is in `PLAN.md` already

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Commit leaves every other branch where it was; `merge/<head>` shows in History's Unmerged map
- [ ] a commit added in the merge folder goes into base with Merge into <base>
- [ ] Merge into <base> refuses after base moved, says why, and Rebase brings it onto the new base
- [ ] Back into <head> puts the work on the PR branch
- [ ] Finish still works in one click
- [ ] the setting puts the next merge's folder beside the checkout
- [ ] closing Ops and coming back offers the committed merge
