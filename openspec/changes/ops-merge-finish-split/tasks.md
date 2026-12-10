# Tasks

Proposal: `ops-merge-finish-split`. Backlog: TASK-308.

## 1. Decide

- [ ] 1.1 what Merge into <base> offers when base moved meanwhile
- [ ] 1.2 where the buttons sit (conflict view, Pull request)

## 2. Backends

- [ ] 2.1 local: split `MergeBeside.finish` into commit (with `merge/<head>`) and merge into base;
  finish stays as the two in a row
- [ ] 2.2 `waiting` finds a committed merge by `merge/<head>`, with commits on top
- [ ] 2.3 abort of a committed merge removes the branch too, after asking
- [ ] 2.4 the relay (`nvimos/merge.lua`) the same, committed there; an older relay degrades to
  Finish alone

## 3. UI

- [ ] 3.1 conflict view: Commit beside Finish; after the commit, Merge into <base>
- [ ] 3.2 Pull request: Merge into <base> while a `merge/<head>` waits for the pair
- [ ] 3.3 the waiting dialog names the branch and the commits on top
- [ ] 3.4 plan: `plan-md/pull-request.md` (the merge worktree, the conflict view)

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Commit leaves base where it was; `merge/<head>` shows in History's Unmerged map
- [ ] a commit added in the merge folder goes into base with Merge into <base>
- [ ] Merge into <base> refuses after base moved, and says why
- [ ] Finish still works in one click
- [ ] closing Ops and coming back offers the committed merge
