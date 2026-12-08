# Tasks

Proposal: `ops-ask-before-losing-work`. Backlog: TASK-289 … TASK-291. The case numbers are the
proposal's.

## 1. Merging (TASK-289)

- [x] 1.1 case 1, Merge again asks about a waiting merge — Ops `787eae6`, relay `b5b36d3`
- [x] 1.2 case 2, "Rebase and merge" says which resolutions it drops — `01b8437` on `PR-losing-work`, relay `3b03137`
- [x] 1.3 case 3, conflicts gone: ask when the merge holds work — `76c6cd0` on `PR-losing-work`

## 2. Switching and updating branches (TASK-290)

- [x] 2.1 case 4, Checkout and discard lists the files it overwrites — Ops `f72499a`, relay `67a9e1f`
- [x] 2.2 case 5, fast-forward: the same list, also with a clean tree — `be0a2ea` on `PR-losing-work`
- [x] 2.3 case 6, switch with a clean tree asks about ignored files — `95b865f` on `PR-losing-work`
- [ ] 2.4 not in the proposal yet: a rebase overwrites ignored files with no question (the Pull request
  button, and "Rebase and merge" when head is checked out); reproduced with plain git

## 3. Ignoring files (TASK-291)

- [x] 3.1 case 7, Ignore and untrack asks before dropping a staged version — Ops `83ef23b`

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] case 1: merge with a conflict, resolve one file, restart Ops, press Merge
- [ ] case 2: have the base move during an open merge, then read the rebase question
- [ ] case 3: make the conflicts go away under a merge with a resolved file
- [ ] case 4: switch with changes and an untracked file the target has
- [ ] case 5: fast-forward with an ignored file that upstream tracks
- [ ] case 6: switch with a clean tree and an ignored file the target tracks
- [ ] case 7: stage, change again, ignore and untrack
