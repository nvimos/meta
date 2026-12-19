# History lanes: a column per branch, no crossing lines

Tags: history, git, ui
Status: Built (2026-12-09, branch `PR-history-lanes`, not merged); the decisions below are the
agent's, for the user to confirm or change; the hands-on look is left.

## Why

The History graph draws its lanes beside the commits, one row per commit. With many branches the
lanes overlap and cross, and the ancestry (which branch sits on which) has to be read out of
crossing lines. The Unmerged map shows the ancestry as a tree, but without the look of the graph:
dots and names, nothing about the branches' commits.

The user (2026-12-09) asked for a third sub view of History, **Lanes**: the lanes of the graph
expanded, each lane its own column, the branches laid out so that no line crosses another, the
pills of the graph kept. The point is to see and emphasise ancestry. It need not keep one row per
commit or per branch: where a strict row layout cannot avoid overlap, the vertical space can be
used, so the view is a layout of stacks and branches rather than a log.

## The idea

A view button **Lanes** beside Graph and Unmerged (key `L`; Esc goes back; `u` goes to the map).

- One **column per branch**: the default branch and every local branch not merged into it.
- Each branch is a **block**: its pill, coloured as in the graph, with the tooltip of the graph's
  pills; "on <parent> · N commits · age"; its two newest subjects.
- **Ancestry runs downwards.** A branch is one tier below the branch it is stacked on, and in a
  column to its right. Columns are in depth-first order, newest sibling first.
- **Lines never cross.** From a parent one line goes down to a bar across the gap under it, and one
  line goes down from the bar to each child. Everything that could meet the bar is in the parent's
  own subtree and deeper than its children, so nothing else touches it. A test checks that no
  block of the parent's tier stands under a bar.
- The view reads from the same load as the Unmerged map (one `graph` call), so it opens as fast.

## The layout, after the user's sketch (2026-12-10)

The first layout (a tree: one bar under each parent, children below or above in a row) read as a
staircase. The user drew the shape: the default branch is the trunk at the bottom left. Each
**vertical line is a stack**, a chain of stacked branches whose pills sit on it, the oldest at the
bottom. A stack either rises straight above the trunk (the first one) or leaves the trunk (or a
pill of another stack) sideways, with a rounded corner, and rises in a column to the right. Where
a stack's line passes the pills of the columns before it, it is beneath them: a new column starts
only where the line has cleared the previous column horizontally.

How it is built: a branch with several children continues its column through the newest child, and
the others fork. The forks of a stack take their columns from its top pill downwards, so that a
lower fork runs under the higher forks' columns and nothing crosses (a test checks it on two
fixtures). Decided by the agent: the newest child continues the stack (the sketch does not say
which one does); the line runs behind the pills, which sit on the pane's colour.

## Click and merge (the user, 2026-12-10)

- **A click on a pill toggles its width**: a name cut with an ellipsis shows whole, a second click
  goes back. A whole pill is centred on its column's line and drawn over its neighbours (it can
  cover a pill beside it until it is cut again). The left pad is wide enough for a long name in the
  first column.
- **A right click on a pill offers Merge into its parent** (the branch it is stacked on; for a
  branch off the base, the base). The merge is Pull request's own (`mergeWithChoices`, the same
  `MergeFlow`), so every check applies: an unsaved buffer on a merged file, my edits in the files
  it changes (stash, discard, move base only, refuse), a base that moved (rebase beside the
  checkout), a merge that waits, a conflict (the merge waits in its worktree, as there). The user
  said the Changes mode's checks apply here too. Decided by the agent: no further confirmation
  dialog, since the menu item is already the explicit choice and the Pull request button has none;
  the base has no menu. After it, the history and the lanes are loaded again.
- **A right click also offers Detach worktree** on a pill whose branch is checked out in a linked
  worktree (the user, 2026-12-10, worded "right-clicking uphill", read by the agent as "a pill").
  Read as `git checkout --detach` in that worktree, not `git worktree remove`: the files and
  changes stay, the branch is free (git refuses a merge into a branch another worktree holds, and
  the relay's own error says "merge it there or detach that worktree"). Removing the folder would
  be the destructive one and is not offered.
  - **Uncommitted work asks first** (the user asked whether there is a rule): the project's worktree
    rule (CLAUDE.md) and TASK-299 say work in a worktree is on no branch, a cleanup that removes
    worktrees would take it, so look at `git status` first and ask. A detach keeps the files, but
    afterwards the work belongs to no branch, so the same question stands. The noise of a
    `pub get` does not count. A status that cannot be read asks too.
  - New in both backends (`worktrees`, `worktreeChanges`, `detachWorktree`; the relay's
    `nvimos.git.worktrees`, `worktree_changes`, `detach_worktree`, committed in `nvimos-relay`):
    only a linked worktree of this repository can be asked about or detached. An older relay shows
    no worktrees and the lanes still load.
  - Open: the main checkout's own branch has no Detach (it is not a linked worktree). Should it?
- Not tried against a real repository: the merge flow is the existing one and was not run from the
  lanes; only the menu and the click are in widget tests.

## Decisions (the agent's; the user can overrule)

1. **Pills, not commits and not cards.** Each column is the branch's pill, as the graph draws it,
   and nothing else: no summary in the row (the user, 2026-12-09, after the first version drew
   cards with a subject). The count of commits, what it sits on and its age are in the tooltip.
   The commits are in the Graph. A later option is to expand a pill.
   **Direction is the graph's** (the user, 2026-12-09): newer above older, so the default branch
   is at the bottom and stacked branches rise above it; the first version had it upside down.
   **Colours are the graph's**: the default branch takes the accent, the others a palette colour
   from a hash of the name (`branchColor`, the same hash as `segmentColor`), so a branch has the
   same colour in every load and every launch; nothing is stored. Two branches can share a colour
   (8 colours); the graph does the same.
2. **The base is the default branch, not the checked-out one.** The map takes the checked-out
   branch as its root; the lanes would then change with every checkout, and "which branches belong
   to which" is a question about the whole repository. Both views exist, so they differ.
3. **Only unmerged branches.** A branch whose tip the default branch reaches is merged and left
   out, as in the map. The graph shows merged work.
4. **A branch whose parent is merged (or none) hangs on the default branch.** The map counts
   these as "elsewhere". The lanes have room for them, and ancestry here means "what is still
   unmerged and on what", so they sit on the base.
5. **A branch whose tip is not among the loaded commits** (older than the 4,000 the load reads) is
   counted in the legend ("N not loaded"), not drawn.
6. **No interaction yet** beyond the tooltip and horizontal and vertical scroll: a click does not
   open the branch in the Graph.
7. **Key `L`** (Shift+L): free, and it keeps `l` as Right. The key goes in `keyTable` and the Keys
   table.
8. **A third button in a narrow bar**: the view bar dropped to icons only when a button has next
   to no room for its label (it overflowed by under a pixel at the narrowest width).

## Open questions for the user

- Should a click on a block (or its pill) go to the branch's tip in the Graph, or filter the Graph
  to that stack (as `f` does)?
- Is the default branch as the one base right, or should the checked-out branch be the root
  (as in the map) when it is not the default one?
- Should merged branches be shown, dimmed, so the lanes also say where a branch was merged?
- Should a block expand to its commits (a column of dots), so the view can stand in for the graph
  on a repository with a few branches?
- Should the column order follow the stacks (as now) or the newest tip first overall?

## Not covered

No window check: the user asked for no visual tests for now. The look (spacing, the block's
height, the colours of the lines) is unseen apart from the widget tests. Many sibling branches
make a wide view that scrolls sideways; a repository with hundreds of unmerged branches is not
considered.

## Worktrees sub view (the user, 2026-12-10)

A fourth History sub view beside Graph, Unmerged and Lanes, key `T`: a simple table of every
worktree of this repository. Left column the branch as a pill (graph colours), right column the
folder. The user knows it overlaps the Crawler mode and wants it anyway: it is limited to this
git's worktrees.

- Decided by the agent: the main checkout is listed too (first), a detached worktree shows a muted
  `detached <hash>` pill, linked ones are sorted by branch name. `RepoBackend.worktrees()` now
  returns the full list; the lanes' menu reads the linked ones from it.
- Open: should a row click or right click do something (open the folder, detach, show the branch in
  the graph)? Today it is read only, with a selectable path.
- Decided by the user (2026-12-10): every row of the Worktrees table is a button (hover, pointing
  hand) and the text stays selectable; a click makes that worktree the open folder, so the table is
  where the worktree is switched. Decided by the agent: the open one has the accent bar; with Neovim
  a click only says the local backend is needed (switching there means starting a Neovim, Repos'
  job). This answers the open question above.

## Also built in this session (2026-12-10)

- The view bar lit the wrong button: it rebuilt only when the graph/sub-view flag flipped, so Unmerged
  to Lanes to Worktrees kept the old highlight. The notifier now carries the shown sub view.
- `v` steps through the four views (Graph, Unmerged, Lanes, Worktrees, round), as `v` toggles the
  diff views in Changes and Pull request (the user). Decided by the agent: it is History's own
  `v`, not the diff layout; `Z` stays free. Open: should `v` rather flip unified/split on the graph?
- The open worktree is marked as in Repos: accent bar, current-row background, "Active Directory"
  (the user).
- The notice for a checkout git refuses because another worktree holds the branch offers "Switch to
  that worktree" (the user): a general action button on a notice (`Notice.actionLabel/onAction`),
  filled by `showActionError` from git's message; local backend only.
- Learned: a `Text` under a `SelectionArea` takes its cursor from `DefaultSelectionStyle`, so the
  pointing hand over selectable text is set there, not with a `MouseRegion` (a test with the mouse
  tracker proves it). A fake backend in a widget test cannot be `_drop`ped by `openFolder`: set
  `session.backend = null` first.
- Not tried in a real window: the table's hover and click, the switch itself (tests open a folder
  that fails), the notice button, the relay's Lua.

## Related backlog task
- TASK-420 (history lanes horizontal scroll): horizontal scrollbar / mouse-drag panning when lanes exceed the view.
