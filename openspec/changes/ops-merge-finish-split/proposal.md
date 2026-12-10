# Finish a conflicted merge in steps: commit, test, then merge where it belongs

Tags: ops, merge, pull-request, settings
Status: Proposed (2026-12-10).
Backlog: TASK-308.

## Why

A merge with conflicts is resolved in its own worktree, in the conflict view: Merge makes the
worktree, I pick sides or edit in nvim, add each file, then press **finish**. Finish does
everything at once: it checks that nothing is left, commits the merge, moves base to it and removes
the worktree. The resolution lands on base without anyone having built or tested it, and the folder
where it could have been tested is gone.

A resolution is code nobody wrote on either branch. It deserves the same chance as any other change:
run the tests, start the app, fix what the merge broke, and only then let a branch have it.

## The idea

Finish becomes a set of steps and targets, and the old one-click finish stays beside them. The
buttons below are the direction, not the final look (the user, 2026-12-10): their names, number and
places may still change, and the plan says so too.

- **Commit**: checks and commits the merge in its worktree, as finish does now, and stops there.
  The worktree stays and gets a branch, `merge/<head>` (for head `PR-ti4-by-sonnet-task-266`:
  `merge/PR-ti4-by-sonnet-task-266`). No other branch moves. I test there and commit fixes on top.
- **Merge into <base>**: fast-forwards base to `merge/<head>`, the fixes included, then removes the
  worktree and the branch. The button names the real base: base is the integration branch,
  whatever its name, not necessarily `main`.
- **Back into <head>**: the work goes to the branch the merge started from, so the PR branch
  carries the resolution and the fixes, and merging it into base later is clean. How exactly is an
  open point below: the straight way conflicts with the rule that base is never merged into a
  branch.
- **Finish** (the old path): commit and merge into base in one click, as today. The user expects it
  to go once the steps have been used for a while; decided later, not here.

### Base moved meanwhile

Merge into <base> only fast-forwards. When base gained commits since the merge started, it refuses
and says why: it names the new commits on base and that a merge into base now would not be the
tested result. It offers **Rebase**: `merge/<head>` is replayed onto the new base, the merge redone
with the resolution already made, the fixes on top, in the same worktree. A conflict the new base
brings opens in the conflict view; then Commit and test again.

It never offers to merge base into `merge/<head>`: that pulls into the branch whatever base gained,
work the branch is not about. The rule goes into `PLAN.md` as a general one (General requirements:
a branch is never brought up to date by merging base into it).

### Where the merge worktree lives

A new Settings item, "Merge worktrees":

- **In the temp folder** (default): under `%TEMP%\nvimos-ops`, in a layout that groups by
  repository, for example `%TEMP%\nvimos-ops\<repo>\merge-<head>` (today: `merge.<repo>.<branch>`
  flat in one folder; the exact layout is open)
- **Beside the main checkout**: `<parent>\<repo>-merge-<head>`, like the `PR-*` worktrees, easier to
  open, build and test

A merge that waits keeps its folder when the setting changes; the setting applies to the next
merge.

## Use cases

**Test before base gets it.** I compare `main` with `PR-ti4-by-sonnet-task-266`; four files would
conflict. Merge opens the conflict view; I pick sides, fix one hunk by hand in nvim, add the four
files and press **Commit**. The note says the merge is committed on `merge/PR-ti4-by-sonnet-task-266`
and names the folder. I run the tests of the touched files there; one fails on a renamed function
the other branch still called. I fix it and commit in that folder. Back in Pull request I press
**Merge into main**: `main` fast-forwards, the folder and the branch are gone, the note says
"Merged PR-ti4-by-sonnet-task-266 into main".

**Base moved while I tested.** Another PR went into `main` meanwhile. Merge into main refuses:
"main has 2 new commits since this merge started (…); merging now would not be what you tested."
I press Rebase; the merge is replayed onto the new `main` with my resolution and fix, nothing
conflicts, I run the tests again and press Merge into main.

**Keep the PR branch the place of the work.** The resolution and the fix should travel with
`PR-ti4-by-sonnet-task-266`, so the PR shows them and a later merge of it is clean. I press **Back
into PR-ti4-by-sonnet-task-266**.

**See it like any other branch.** While the merge waits, History lists `merge/PR-ti4-…-266` in the
Unmerged map, and Pull request can show it against `main`. Today a committed merge waiting in its
folder is on no branch, which neither `git branch --no-merged` nor the Unmerged map sees (the same
gap as TASK-299).

**No time to test.** A one-line conflict in a README: I press **Finish**, as today.

**Coming back later.** I closed Ops with the merge committed and not merged. Next time Merge on the
same pair says a merge of that head is waiting on `merge/<head>`, with the commits on top, and offers
to open it or to merge it; starting over would delete the branch and my fixes, so it asks first.

## Open points

- **Back into <head>, decided (the user, 2026-12-10):** the user picks the way each time in a
  dialog that states each one's cost, Rebase head the default (the cleanest history); once head
  has the work, the merge worktree and `merge/<head>` are removed; it stops on head, merging into
  base is a separate Merge later. The three ways:
  1. head fast-forwards to `merge/<head>`: simplest, and head then has the merge commit, so base's
     commits up to that point are in head's history. That is the same graph as merging base into
     head, which the new rule forbids.
  2. only the fixes made after the merge commit are picked onto head (`cherry-pick`): head stays
     clean, but the resolution itself stays behind, and a fix that relies on base's code may not
     apply.
  3. no merge at all: head is rebased onto base, the conflicts resolved commit by commit in the
     conflict view, then head merges into base cleanly. Head's history stays its own; the
     resolution is spread over its commits. This is the rebase the rule prefers.
- After the split, does the old one-click **Finish** stay? Kept for now; the user expects to remove
  it.
- The temp layout of the merge worktrees.
- Which buttons sit where: Commit and Finish in the conflict view; Merge into <base> and Back into
  <head> in the conflict view after the commit, and in Pull request while a `merge/<head>` waits
  for the pair.

## Technical notes

- Today: `MergeBeside.finish` (`lib/local/merge_beside.dart`) commits, then `forward` (base checked
  out here) or `_moveBase` (`update-ref` guarded by the merge's first parent), then
  `_removeWorktree`. The relay does the same in `nvimos/merge.lua` (`finish`). Both backends get the
  split (names open: `RepoBackend.mergeCommit`, `mergeInto`), the relay committed on its own; an
  older relay offers Finish alone.
- Commit: the merge commit as now, then `git switch -c merge/<head>` in the worktree (detached
  today). A `merge/<head>` that exists already is refused, not overwritten; a branch named `merge`
  alone blocks every `merge/<head>`: refused with that reason.
- Merge into base: base must still be the merge's first parent and an ancestor of `merge/<head>`;
  then `forward` / `_moveBase` with the branch tip; then remove the worktree and delete the branch.
- Rebase: `git rebase --rebase-merges --onto <new base> <old base> merge/<head>` in the worktree,
  with `rerere` on for the merge so the recorded resolution is reused; a conflict stays in the
  worktree and opens the conflict view (unlike the Rebase button, which undoes a conflicting rebase).
- `waiting` reads a committed merge as `HEAD^2` today, so it loses the merge once a fix is committed
  on top. It finds the merge by its branch instead: `merge/<head>` exists and base lacks its tip;
  the merge commit is the first merge commit on `<base>..merge/<head>`.
- Abort on a committed merge removes the worktree and the branch, after the same question as a
  waiting merge (it loses the fixes).
- The setting: `Prefs`, one value (`temp` / `beside`); `MergeBeside.pathFor` reads it. The relay
  takes the folder from Ops.
