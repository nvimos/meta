# Finish a conflicted merge in two steps: commit, then merge into base

Tags: ops, merge, pull-request
Status: Proposed (2026-12-10).
Backlog: TASK-308.

## Why

A merge with conflicts is resolved in its own worktree (`%TEMP%\nvimos-ops\merge.<repo>.<branch>`),
in the conflict view. Once every file is added, one button, **finish**, does everything at once: it
checks that nothing is left, commits the merge, moves base to it and removes the worktree. The
resolution lands on base without anyone having built or tested it, and the folder where it could
have been tested is gone.

A resolution is code nobody wrote on either branch. It deserves the same chance as any other change:
run the tests, start the app, fix what the merge broke, and only then let base have it.

## The idea

Split finish into two steps, and keep the old one-click finish beside them.

- **Commit**: checks and commits the merge in its worktree, as finish does now, and stops there.
  The worktree stays where it is and gets a branch, `merge/<head>` (for head `PR-ti4-by-sonnet-
  task-266`: `merge/PR-ti4-by-sonnet-task-266`). Base does not move.
- **Merge into <base>**: fast-forwards base to `merge/<head>`, with every commit I added there after
  the merge, then removes the worktree and the branch. The button names the real base: base is the
  integration branch, whatever its name, not necessarily `main`.
- **Finish** (the old path): commit and merge into base in one click, as today. The user suspects it
  will go once the two steps have been used for a while; that is decided later, not here.

Base is whatever the pair's base picker shows; nothing here assumes `main`.

## Use cases

**Test before base gets it.** I compare `main` with `PR-ti4-by-sonnet-task-266`, four files would
conflict. Merge opens the conflict view; I pick sides, fix one hunk by hand in nvim, add the four
files and press **Commit**. The note says the merge is committed on `merge/PR-ti4-by-sonnet-task-266`
and where its folder is. I open a terminal there and run the tests of the touched files. One fails:
a renamed function the other branch still called. I fix it and commit in that folder. Back in Pull
request I press **Merge into main**: `main` fast-forwards to my commit, the folder and the branch are
gone, the note says "Merged PR-ti4-by-sonnet-task-266 into main".

**See it like any other branch.** While the merge waits, History lists `merge/PR-ti4-…-266` in the
Unmerged map, and Pull request can show it against `main` (the resolution and my fix as a diff).
Before this change a committed merge waiting in its folder was on no branch, which neither
`git branch --no-merged` nor the Unmerged map sees (the same gap as TASK-299).

**No time to test.** A one-line conflict in a README: I press **Finish**, as today.

**Base moved meanwhile.** Someone merged another PR into `main` while I was testing. **Merge into
main** refuses: base is no longer where the merge started, so it is not a fast-forward. It names
the new commits on base; what to offer then is an open point below.

**Coming back later.** I closed Ops with the merge committed and not merged. Next time, Merge on the
same pair says a merge of that head is waiting, committed on `merge/<head>`, and offers to open it
(the folder, the branch) or to merge it into base; starting over would delete the branch and my
fixes, so it asks as it does now for a waiting merge.

## Open points

- After the split, does the old one-click **Finish** stay? Kept for now; the user expects to remove
  it.
- The worktree stays in `%TEMP%` for now. Testing there means a `pub get` (or the project's own
  setup) in a temp folder; a folder beside the repo, like the `PR-*` worktrees, may suit testing
  better. Not part of this change.
- Base moved while I tested: offer to merge base into `merge/<head>` (a second merge on the merge
  branch), to start over from the new base (losing the fixes unless they are carried over), or only
  refuse and say so. Not decided.
- Which buttons sit where: Commit and Finish in the conflict view; **Merge into <base>** in the
  conflict view after the commit, and in Pull request while a `merge/<head>` waits for the pair.

## Technical notes

- Today: `MergeBeside.finish` (`lib/local/merge_beside.dart`) commits, then `forward` (base checked
  out here) or `_moveBase` (`update-ref` guarded by the merge's first parent), then
  `_removeWorktree`. The relay does the same in `nvimos/merge.lua` (`finish`). Both backends get the
  split (`RepoBackend.mergeCommit`, `mergeIntegrate`, names open), the relay committed on its own.
- Commit: the merge commit as now, then `git switch -c merge/<head>` in the worktree (it is detached
  today). A `merge/<head>` that exists already is refused, not overwritten.
- Merge into base: base must be an ancestor of `merge/<head>` and still at the merge's first parent
  (the same guard as now); then the same `forward` / `_moveBase` with the branch tip, not the merge
  commit; then remove the worktree and `git branch -D merge/<head>` (after the move it is merged, so
  `-d` would do too).
- `waiting` reads a committed merge as `HEAD^2` today; with commits on top of the merge it finds the
  merge commit by the branch instead (`merge/<head>` exists and base lacks its tip). `canGoOn` and
  the waiting dialog say "committed on merge/<head>" and how many commits are on top.
- Abort on a committed merge removes the worktree and the branch, after the same question as a
  waiting merge (it loses the fixes).
- `merge/` with a slash: a branch named `merge` alone would block every `merge/<head>`; refuse with
  that reason.
