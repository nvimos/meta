# History graph: branches and commits as a tree

Tags: history, git, ui
Status: Needs Test, for TASK-234. Built 2026-11-28 (`6eb46a7`, `36bff64`, then the follow-up
branches: ranges, stacked pulls, grouped stacks, merge diff, filters, divider, columns, merge rows);
the tests pass (2026-11-30). The hands-on look is left, and the merge row's background is still for
the eye (see Open).

## Why

The History mode is a "not built yet" note. Its proposal, `history-mode` (TASK-190), specifies the
Stack view (branches in merge order, restack, merge next) and leaves the second view open: "a commit
log (graph or flat)". That second view is what is missing day to day. Ops shows one pair of branches
as a pull request, but not where a commit came from, which branch it was made on, how the stacked
pull requests sit on each other, or what happened in the repository commit by commit.

GitHub's commit list and network graph, and desktop clients like Fork, GitKraken, Sourcetree and
`git log --graph`, all answer this with one picture: commits as rows, newest on top, and to the left
of them a lane per line of work, with the branch names stuck to the commits they point at. Ops gets
the same picture, in its own style, and a detail panel per commit.

## The idea

A **Graph** view in the History mode (shown first until the Stack view exists; the view bar holds
both later). Three parts, side by side as in the Pull request mode:

- **The graph list**: every commit of the local branches (and the remote-tracking ones of the
  default branch), newest first, in topological order. Each row: the lanes (a dot on its own lane,
  lines to its parents), the branch and tag labels that point at it, the subject, the author, the
  relative date and the short hash.
- **The branch a commit came on**: every commit belongs to exactly one branch, and the lane takes
  that branch's colour. The default branch claims its first-parent line first; then each other
  branch claims the commits on its own first-parent line that nobody claimed yet; a commit no
  branch points at any more (a merged and deleted branch) takes the name from the merge commit that
  brought it in (`Merge branch 'x'`, `Merge pull request #12 from y/x`), else "unnamed". The detail
  says it in words: "on PR-time-the-actions, merged into main by 4f2c1a0".
- **Stacked pull requests as elements**: a local branch that sits on another one (its parent, as
  the Stack view finds it: the nearest other local branch that is an ancestor) is drawn as a
  segment: its commits since the parent share a coloured band and a header row with the branch
  name, "on <parent>", and its commit count. A stack of three reads as three bands on one lane.
- **The commit detail** (right): the full message, the author and committer with dates (absolute
  and relative), the hash and parents (clickable, they jump in the list), the branch it came on,
  the labels at it, and the files it changed with `+`/`−` counts, as a file tree like the Pull
  request mode's.
- **The diff**: a click on a file of the detail opens its diff against the first parent, in the
  diff pane the other modes use (Unified / Split from the view bar). For a merge commit the files
  are those against the first parent, i.e. what the merge brought in.

Keys follow the pane rules: `j` / `k` move in the graph list, Right goes to the detail's file list,
Right again to the diff; Enter on a file opens its diff; `y` copies the hash. A branch label opens
the Pull request mode with that branch as head (a jump that records itself for Back).

## Use cases

**Where did this commit come from?** Mira sees `fix the 95 px overflow` in main's log. In History
she clicks the row: the detail says "on PR-snappy-fixes, merged into main by 7b1a311", the lane is
PR-snappy-fixes's green, and the files list shows `detail_parts.dart +14 −6`. A click on it shows
the change.

**Stacked work.** Three agents built `PR-keys-a`, `PR-keys-b` on it and `PR-keys-c` on that. The
graph shows one lane with three bands, each headed "PR-keys-b · on PR-keys-a · 3 commits". Mira sees
at a glance that b is not merged yet and c is waiting on it.

**Commit by commit.** Mira steps down the list with `j`; the detail follows: message, author, date,
files. She goes Right into the files and Right again into the diff, and Left twice back to the list.

## Decided (2026-11-28, the user)

- **Refs**: the local branches and the remote default branch (`origin/main`), as in the first cut.
- **Merged work**: a merged and deleted branch keeps a colour of its own and its name from the
  merge commit.
- **Stacks**: both. The bands stay in the timeline (as built), and a toggle switches to a grouped
  view: one foldable heading per stack ("stack: PR-a → PR-b → PR-c, 7 commits"), its commits under
  it, grouped by branch.
- **Range**: predefined ranges, no date pickers: 7 days, 30 days, 6 months, 1 year, 3 years, full
  history (7 days was added and made the default on 2026-11-30, it was 30 days).
  - a split button in the header, "7 days ▾": the label steps to the next wider range (and from
    full history back to 7 days), the ▾ opens a menu with all six; a key does what the label does
  - the range is kept per repo in the app's local state (`state.json`, `Prefs`); a range saved
    before the default changed stays
  - a repo opened for the first time starts at 7 days and widens on its own, step by step, until
    the range shows a commit; no "no commits in the last 7 days" message. Only a repo without any
    commit says so ("No commits yet")
  - a branch or stacked branch with commits in the range pulls in what it depends on, older than
    the range: its commits back to where it leaves its parent branch (the merge base), so a band
    never starts out of nowhere
  - every range loads in pages of 500 commits; the next page comes when the list reaches its end,
    so full history on a big repo never freezes the app

- **Merge commits**: by default the files and diff against the first parent, everything the merge
  brought in. A toggle in the commit detail (a button, shown on merge commits) switches to what
  the merge itself had to do, the combined diff (`git show --cc`), and back.

- **Filters**: all three, to try out and decide on later: only this stack (a key on a commit
  shows just its stack and the base it starts from, again for everything), a text search over
  messages, authors and hashes, and by path (only commits that touched a file or folder).

- **Views**: the Graph opens first; the Stack view (`history-mode`, TASK-190) is the second view of
  the mode's view bar, built later.

- **Divider** (2026-11-30): the divider between the graph and the commit detail is draggable. It
  is fixed in the first cut (5 : 6). The drag is responsive: the divider stays under the pointer
  and the view doesn't lag, also with a long graph and a large diff open.

- **Columns** (2026-11-30): the columns of the graph list (left) can be turned on and off. A second
  dropdown next to the range one lists all the columns, each with a check mark; a click on one
  shows or hides it. A typical column header was considered; the dropdown is what to build first.
  - any column can be turned off, the subject too, but at least one stays: the last one showing is
    checked and dimmed
- **Detail on and off** (2026-11-30): a toggle button shows or hides the commit detail, at any
  width.
- **Narrow windows** (2026-11-30): without room for 280 px a side, both sides show at 5 : 6, and the
  dragged width comes back when there is room. When that gets too narrow as well, one side shows
  at a time, with a button on it to show the other (the limit, 200 px for the smaller side, is a
  first guess, not the user's number).
- **Merge commits in the list** (2026-11-30): the row of a merge commit has a slightly different
  background colour, maybe a gradient. It works a bit like a divider: a marker in the list between
  the commits around it. Only the background changes: no icon, no bold text, no thin line. The
  commits between two merges look as they do now.
- **Pills in a column** (2026-11-30): the pills (branches and tags) are a column of their own. In
  front of the subject they push it to the right, by a different amount on each row, which looks
  untidy. A commit without pills leaves the column empty, so every subject starts at the same place.
  - the text beside a pill ("on PR-a · 2 commits") is removed for now, it doesn't say much; it is in
    the tooltip of that branch's pill instead, also for the branch headings of the grouped view
- **Heading row** (2026-11-30): a row above the list says what each column holds. It stays put when
  the list scrolls. It is also the place for controls: the first one is a right click, which opens
  the list of columns with check marks, the same one as the columns button (which stays). More
  controls may follow.
- **Plain merge subjects** (2026-11-30): a merge whose subject is only `Merge branch 'PR-x'` shows a
  tiny merge icon followed by `PR-x` in the list, 2 px smaller than the other subjects. This
  replaces "no icon" of **Merge commits in the list** for these merges. Any other subject is shown
  as it is, also `Merge branch 'PR-x' into main`.
  - the text of all subjects lines up, as if each had an icon: without one its room stays empty
- **Dates** (2026-11-30): the date column shows `45m` or `1d`, without "ago": the column says what
  it is. Its tooltip has the date and time in one predictable format, `2026-11-28 22:33` (local
  time). The detail and the Pull request mode keep "ago".

## Open (for the user)

- **The merge row's background**: a flat colour or a gradient, to be judged in the app. Suggested
  first try: a gradient, strongest at the left and fading out to the right.
- Otherwise nothing yet; the next round comes after the user has used the build with the answers
  above.

## Technical

- New git query `graph(limit)` in both backends (CLAUDE.md, Git and files): `git log --topo-order
  --date-order? -n <limit> --format=%H%x1f%P%x1f%an%x1f%ae%x1f%aI%x1f%cn%x1f%cI%x1f%s%x1f%D%x1e
  <local branches> <origin/default>`; the relay gets `nvimos.git.graph(limit)` in `lua/nvimos/git.lua`,
  `LocalBackend.graph` runs the same; an older relay degrades to "History needs a newer relay".
- New git query `commit(sha)`: the full message (`%B`) and the file list with counts
  (`git show --numstat --format= <sha>` against the first parent; `-m --first-parent` for merges);
  the per-file diff reuses `diff(<sha>^, <sha>)` / `diffFile`, so the diff pane is the existing one.
- `lib/state/history.dart` (`HistoryState`, a `ChangeNotifier`): the commits, the lane layout and
  the branch attribution, computed once per load (the model is immutable); the selection is its own
  `ValueNotifier` (CLAUDE.md, Performance), so a move rebuilds the highlight and the detail only.
- Lane layout: the usual "git log --graph" assignment over the topo-ordered list (a lane per open
  child chain, freed when the chain ends), drawn by one `CustomPainter` per row from the row's
  lane snapshot, so a row is cheap and the list is a `ListView.builder`.
- `lib/ui/history_view.dart` (the mode), `lib/ui/history/graph_list.dart`,
  `lib/ui/history/commit_detail.dart`; the shell's `ModePlaceholder(Mode.history)` goes away.
- The divider (3.6), following the drag rules in CLAUDE.md (For future Flutter projects):
  - start from `SidePane` (`lib/ui/side_pane.dart`), the Add and Ignore pane's draggable edge. It
    already anchors the drag, keeps the width in a `ValueNotifier` only the pane listens to, and
    passes its content through as a ready `child` in a `RepaintBoundary`. Its 360 px default and
    60 % limit are constants, so History needs its own values; undragged keeps today's 5 : 6
  - `ResizablePane` is not the model: its drag is a `setState` on the pane
  - the graph goes in its own `RepaintBoundary`; a drag rebuilds neither the graph nor the detail
  - as for the other panes: the resize cursor, at least 280 px a side, double click to reset. The
    width is saved in `Prefs` under its own key, at the end of the drag and not on each move
    (`Prefs` writes its file synchronously)
  - a width change still lays out the visible rows, the message and the diff. Measure that with a
    `history.resizeDetail` span (`markPainted()`, once per frame), on a long graph with a large
    diff, unified and split, wrapped and not, before optimizing; check the feel in a profile build
  - tests in `history_view_test.dart`: several moves without a pump change the width by exactly
    their sum; after a drag the graph list and the detail are `identical`; past a limit and back,
    the divider is under the pointer again; the saved width is restored
- The columns dropdown (3.7):
  - a button beside `RangeSplitButton` (`lib/ui/history/history_header.dart`), with the pointer
    cursor, a tooltip and its own semantics node; `MenuAnchor` with a `CheckboxMenuButton` per
    column (`closeOnActivate: false`), so several can be toggled with the menu open
  - all columns are on until changed; the choice is saved in `Prefs`, for all repositories. Save
    the hidden columns by name and drop unknown names on reading, so a column added later shows
  - a toggle shows at once and needs no git call: the shown columns are their own `ValueNotifier`,
    so only the visible rows are rebuilt, not the header, the filters or the detail. The subject
    takes the room a hidden column leaves
  - hidden by choice and hidden for lack of room are separate: work in progress on
    `graph_list.dart` (2026-11-30) drops the author, then the hash, then the date in a narrow
    pane. The menu shows the choice: a checked column may still not fit, and an unchecked one
    never comes back on its own. A resize never changes the choice
  - the grouped view follows the same choice; its rows have no lanes, so that one doesn't change it
    (the labels do since 3.9)
  - tests in `history_view_test.dart`: each column off and on, in the timeline and grouped; the
    menu stays open; the choice is restored; a resize keeps it; `expectTooltipsInSemantics`
- The merge rows (3.8):
  - a merge has more than one parent in git, whatever its subject says (a fast-forward or a squash
    is not a merge). Keep that fact from before a filter: the stack and text filters and git's
    path-limited log rewrite the parents, so `parents.length` on a filtered row can miss a merge or
    invent one. The path-limited log needs the real parents as well (`%P` is rewritten there), in
    both backends. The ring on the dot uses the same fact; the lanes keep the rewritten parents
  - the background's colours are new ones in `C` (`lib/ui/theme.dart`), weaker than `C.surface2`
    (selected) and `C.hover`, which both replace it. `HoverRow` has no background for a resting row,
    so it gets an optional one that takes a colour or a gradient (a shared `const`, not one per
    row). It fills the whole row, whichever columns are on (3.7); the stack bar on the left edge
    stays as it is, and the lanes are drawn over the background without gaps
  - the timeline and the grouped view look the same; the row height doesn't change, and it is
    worked out once per load, not per build
  - tests in `history_view_test.dart`: a merge and an ordinary commit in both views; a selected and
    a hovered merge; a merge that keeps its look under each of the three filters, and an ordinary
    commit that doesn't get it; the subject turned off
- The pill column (3.9):
  - `GraphRowLayout` gives it a width that depends only on the row's width and the columns that are
    on, never on the row's own pills: at most 200 px and at most 40 % of the room the labels and
    the subject share. Without the subject it takes all of that room. Still layout only, no rebuild
  - longer pills are cut short as before. Each pill has its own tooltip: its full name and, for the
    tip of a stacked branch, the stack note on a second line (no longer shown in the column)
  - the Labels check mark turns the column on and off, in the grouped view as well, and the subject
    takes its room. Grouped with only lanes and/or labels on, the subject still stands in
  - tests in `history_view_test.dart`: in both views the subjects of rows with no, short, long and
    several pills start at the same x, at several widths; nothing overflows; Labels off and on
- The heading row (3.10):
  - it is above the `ListView`, not in it, so it needs no sliver and `revealRange` stays as it is
  - it is laid out by the rows' own `GraphRowLayout`, with the same insets (the timeline's 3 px
    stack bar, the 10 px on the right) and the same first cell (the lanes' width, or the grouped
    view's dot, without a heading). It listens to the columns itself, so a toggle rebuilds the
    headings and the visible rows, not the list
  - the columns' names are those of the menu; a column that is hidden or doesn't fit has no heading
  - the menu is one widget, `ColumnsMenu` (the `MenuAnchor` and its check marks): the button opens
    it below itself, the heading row where the right click was. Closing it gives the keys back to
    the list. The row has the pointer cursor, a tooltip, and a semantics node apart from the menu's
  - tests in `history_view_test.dart`: each heading lines up with its cells in both views at several
    widths; it stays put on a scroll; a right click opens the menu, which hides a column and its
    heading and stays open; `expectTooltipsInSemantics`, also with the menu open
- The plain merge subjects (3.11):
  - the whole subject has to match (`^Merge branch '([^']+)'$`) and the commit has to be a merge
    (3.8). It is worked out once per commit (a `late final` with a shared `RegExp`), not per build.
    `mergedBranchName` is not the test: it also matches longer subjects, for the branch names
  - the icon is `Icons.merge_type_rounded`, a variation of the Pull request mode's `merge_type`, so
    there is no asset. The icon has the semantics label "Merged"
  - only the list changes: the detail and the text filter keep the full subject
  - tests: what matches and what doesn't; the icon, the name and the size in both views, when
    filtered and in a narrow pane; the detail's subject
- Tests: the attribution and lane layout on fixture git output (`history_test.dart`), the view on a
  small `makeRepo()` repo with a stack of two branches and a merge (`history_view_test.dart`), local
  backend `graph` / `commit` (`local_backend_test.dart`), `expectTooltipsInSemantics`.
- Keys into `keyTable` (`lib/ui/help_view.dart`) and PLAN.md's Keys table; a History section in
  PLAN.md.
