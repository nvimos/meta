# Stacked commits / stacked branches mode for Ops

Status: Open proposal, not decided. There is no backlog task yet; one gets made if we go ahead.

Note (2026-11-30): `history-mode` covers merge order, merge next and restack, and the History graph
shows stacks. Only here: fixing a lower piece, split, reorder, fold, move and drop.

## Why

Big branches are hard to review and slow to merge. A stack is the usual answer: a chain of small
changes where each builds on the previous one, `main <- A <- B <- C`, instead of one large branch.
Each piece can be reviewed and merged on its own, in order, and the later pieces keep moving while
the earlier ones are under review.

This fits how work already arrives here. Claude agents work in worktrees and leave `PR-*` branches,
and a piece of work often comes as several small branches sitting on top of each other. Today Ops
reviews one `base..head` pair at a time (Pull request mode) and merges it with one button. Reviewing
a chain in order, and keeping it tidy when a lower piece changes, is done by hand with `git rebase`.
That is the part Ops could take over.

## The idea

A stack mode shows a chain of pieces from the bottom (nearest `main`) to the top, and lets me work
on it: look at each piece's own diff, add a piece on top, change a lower piece and have everything
above it follow, and merge from the bottom up. Nothing is pushed and there is no forge; Ops stays
local-first.

There are two ways to cut a stack, and we do not know yet which is right.

**Stacked commits.** One branch, a series of clean commits; each commit is the review unit (the
Gerrit / patch-series style). Changing an earlier commit means an interactive rebase: make a
`git commit --fixup=<commit>` and run `git rebase -i --autosquash`, or let `git absorb` pick the
commit. Cheap to set up, one branch to name and switch, but a piece cannot be merged or checked out
on its own, and Pull request mode (which compares two branches) has nothing to compare for a single
commit.

**Stacked branches.** One branch per piece, each based on the previous one:
`main <- feat-1 <- feat-2 <- feat-3` (the Graphite / Sapling / ghstack / git-branchless style). The
review unit is the branch, and its diff is against its parent branch, not `main`. This maps directly
onto what Pull request mode already does (`base..head`, with the base being the parent) and onto the
`PR-*` branches agents leave. The cost is restacking: changing `feat-1` means rebasing `feat-2` onto
the new `feat-1`, then `feat-3` onto the new `feat-2`. Git 2.38 and later has
`git rebase --update-refs`, which moves all branch pointers of a stack when the top one is rebased,
so restacking is one command. Merging the bottom branch means the rest must move onto `main`; after
a squash merge that needs `git rebase --onto main <old-parent> <branch>`.

My lean is stacked branches: they reuse Pull request mode's pairs and the `PR-*` branches, and they
let the bottom piece be merged alone. Stacked commits stay a possible later view of the same list
(a single branch shown as one piece per commit). Both are listed in the open questions.

Where it lives is open too. I lean towards a view inside Pull request mode (a stack is a list of
pull-request pairs, with the same diff, files and commits panes) rather than a mode of its own, but
a separate mode would keep Pull request simple. Either way the operations are the same:

- show the stack: pieces in order, each with its parent, ahead/behind and a status
- create the next piece on top
- amend or fixup a lower piece and restack everything above it
- reorder, split a commit, fold a piece into the one below, move a piece onto another parent, drop
  a piece
- sync after the base moved (restack onto the new `main`)
- merge from the bottom up

A conflict while restacking stops the operation cleanly and is reported with the trace; the rebase
is aborted, never left half-applied.

Prior art, by name only: Graphite, Sapling, git-branchless, ghstack, Gerrit, `git rebase
--update-refs`, git-absorb, jj.

## Use cases

**Reviewing what an agent left.** Mira asks Claude for a settings page. It comes back as three
branches, `PR-settings-model`, `PR-settings-store` on top of it and `PR-settings-ui` on top of that.
Mira opens the stack and sees three pieces, each with its diff stat, the bottom one lit. She reads
the model piece's diff against `main`, presses down to the store piece and reads only what it adds
on top of the model, and so on. She never has to read the whole thing at once. (Applies: showing the
stack, per-piece diff against the parent.)

**Fixing a lower piece.** Reading the store piece, Mira spots a wrong default in the model. She
selects the model piece, makes the one-line fix in Changes mode and chooses to fixup that piece.
Ops amends it and restacks the store and UI pieces on top; the stack list shows all three updated.
If the UI piece had conflicted, she would see the error text and the stack unchanged. (Applies:
amend a lower piece, restack, clean stop on conflict.)

**Landing it in order.** The model piece is good. Mira merges it into `main` from the stack; the
store piece is rebased onto `main` and becomes the new bottom, with the UI piece on top of it. She
carries on with the next piece the same day while the UI piece is still under review. (Applies:
merge the bottom, restack the rest.)

**Splitting a big commit.** Joon has one large commit on `feat-search` mixing an index change and
the search box. He opens the stack, selects the commit, splits it into two pieces and sees
`feat-search` become two stacked branches he can review one by one. (Applies: split a commit,
stacked branches from commits.)

## Technical

The git work is done by the backend plugin (Lua, `nvimos.git.*`, the repo.git helper) over RPC; the
app runs no git itself. The stack operations would be new backend calls, and the app a view over
them.

Finding the stack. No metadata file is strictly needed (as in the kanban-board-mode proposal:
derive, don't store). From the ancestry of the local branches: a branch whose tip is an ancestor of
another branch's tip is below it (`git merge-base --is-ancestor <a> <b>`, `git branch --contains
<tip>`), so the chain from `main` up to a chosen top follows from the branch tips. The prish tooling
already records a base per branch (`branch.<name>.prishBase` or similar; to be checked), which
could serve as a recorded parent instead.

Commands, per operation:

- diff of a piece: `git diff <parent>...<piece>`; its commits: `git log <parent>..<piece>`
- create on top: `git switch -c <next> <top>` (then commit in Changes mode)
- amend a lower piece: stage the change, `git commit --fixup=<commit>`, then
  `git rebase -i --autosquash --update-refs <base>` with `GIT_SEQUENCE_EDITOR=true` so it runs
  without an editor; for branches, `--update-refs` moves the pieces above
- restack after the bottom changed: `git rebase --update-refs <new-base> <top>`, or per piece
  `git rebase --onto <new-parent> <old-parent> <piece>` (needed after a squash merge)
- reorder, drop, fold: edit the todo list of `git rebase -i --update-refs`
- split a commit: `git rebase -i` with `edit` on it, `git reset HEAD^`, commit in two parts; for a
  branch split, `git branch <name> <commit>` at the cut
- move a piece: `git rebase --onto <new-parent> <old-parent> <piece>`
- merge the bottom: `git merge --ff-only` (or `--no-ff`, as Pull request mode makes a merge commit
  today) into the base, then restack the rest onto it
- on any failure: `git rebase --abort`, and report the error; the working tree must be clean (or
  the same "asks before wiping" rule as the branch switcher in Changes mode applies)

Where it fits in Ops:

- Pull request mode: the stack view is a list of its pairs, one per piece, each reusing the diff,
  files and commits panes with the parent as base. Changes mode: committing onto the top of the
  stack, and a "fixup a lower piece" choice next to the commit button that restacks. Tasks and
  Directories are untouched.
- Visual: a vertical list of pieces, bottom to top, each with name, diff stat and status (up to
  date, needs restack, conflicts, merged), the current piece lit. Keys like the other modes: j/k
  between pieces, Enter opens the piece's diff, a key to restack. A new key also goes into
  `keyTable` (Help) and the Keys table in `PLAN.md`.
- State in a `ChangeNotifier` under `lib/state/`, so tests can drive it without widgets.

## Open questions

- Commits or branches as the unit of the stack? (Lean: branches, with a one-branch-per-commit
  view later, if wanted.)
- A new mode, or a stack view inside Pull request? (Lean: view inside Pull request.)
- Derive the stack from branch ancestry, or record a parent per branch? Deriving needs no extra
  state and cannot go stale, but cannot tell two branches on the same tip apart, nor a deliberate
  parent from an accident. A recorded parent is exact but is state that can drift when branches are
  renamed or rebased outside Ops.
- What does "submit" mean in a local-first app? Probably nothing, or a local fast-forward merge of
  the bottom piece.
- How does merging the bottom piece restack the rest, and merge commits or fast-forward? A merge
  commit keeps the bottom branch's tip an ancestor of `main`, so the rest need no `--onto`; a
  squash needs it.
- Agent worktrees: `PR-*` branches stacked on each other. The prish rebase onto the base already
  exists; for a stack the rebase has to go onto the parent branch instead, and `/prish-merge` has
  to learn the order.
