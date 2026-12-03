# ops: branches from every remote, in every branch picker and in History

Tags: ops, git, ui
Status: Open proposal (backlog TASK-257)

## Why

Every branch list in Ops reads only the local branches (`refs/heads`). The Pull request pickers,
the branch switcher in Changes and the `merged` marks all see what was created or checked out on
this machine, nothing else. History draws the local branches plus `origin/main` (or `master`) and
has no way to choose what it draws.

A branch that exists only on a remote is invisible. A colleague's branch on GitHub, a run branch on
the Mac (`m1/mac-run/main`), a branch pushed from another machine: to look at one, I go to the
terminal, fetch, create a local branch, then come back. Comparing against `origin/main` as it is on
GitHub, rather than my possibly stale local `main`, isn't possible at all.

And remote branches are only as fresh as the last fetch. Fetching by hand is easy to forget, and a
stale `origin/main` quietly gives the wrong picture: a branch looks behind when it isn't, a commit
looks unpushed when it is.

## The idea

Every place that lets me pick a branch offers the branches of every remote, and History fetches on
its own so what it shows is current.

### The picker

One branch list, shared by Pull request (base and head) and Changes (the branch switcher):

- the local branches first, open, as today
- then one section per remote, with the remote's name as its header (`origin`, `m1`), collapsed;
  Right or a click on the header opens it, Left closes it
- a remote branch that a local branch tracks (its upstream) has no row of its own: it folds into the
  local row, which shows how far apart they are (ahead/behind marks); the sections list only the
  remote branches no local branch tracks
- typing filters across everything, the collapsed sections included, and opens the sections that
  have a match
- a key and a button in the picker fetch now: the remote whose section has the cursor, or all
  remotes

### Pull request

Base and head each take any ref, local or remote: head `m1/feature` against base `origin/main`
compares what is on the Mac with what is on GitHub. Merge and rebase act only on a local head; with
a remote head they are dimmed, with a tooltip saying why.

### Changes: switching to a remote branch

Picking a remote branch that no local branch tracks does what the setting **Picking a remote
branch** says:

- **Detach** (the default): check out its commit, detached; no local branch is made
- **Track it**: create a local branch of the same name that tracks it and switch to it (what
  `git switch <name>` does)
- **Ask**: a small dialog with the local name filled in, and Track it or Detach

Uncommitted changes follow the same guard as any switch today: they refuse the switch unless I say
what happens to them (stash or discard). Nothing is lost silently, whatever the setting.

### History

- a ref filter: a picker where I tick the refs to draw, local and remote, in the same sections as
  above. Nothing ticked is today's default (the local branches and `origin/main`)
- the graph labels remote refs with their remote's name, for every remote, not only `origin`
- automatic fetch: while History is shown, a quiet `git fetch --all --prune` when it is shown and
  then every 5 minutes. Nothing is fetched while another mode is shown. The graph reloads when a
  fetch changed a ref
- a failed fetch (offline, a remote that is asleep) is a dim note in History's header ("fetched
  14:02 · m1 unreachable"), not an error pane or a snackbar
- the branch pickers of Pull request and Changes don't fetch on their own; they show what the last
  fetch (from History, the picker's fetch key or the terminal) brought in

### Settings

Two entries in the Settings mode:

- **Picking a remote branch**: Detach (default), Track it, Ask
- **Fetch remotes automatically in History**: on (default), off

Each is set for all repositories, and a repository can keep its own value, the way the rail can be
arranged per project (`ops-rail-per-project`): a box "for this repository only" next to it.

## Use cases

- I open Pull request, set base to `origin/main` and head to `m1/mac-run/main`, an open section I
  reached with Right on `m1`. The file list shows what the Mac's run has that GitHub doesn't. Merge
  is dimmed: the head is not mine to merge into.
- In Changes I pick `origin/fix-login`, a colleague's branch I never had. The checkout is detached
  on its commit; the header says so. I had an edited file: Ops asks first, I choose stash.
- In a repo where I always want local branches, I set **Picking a remote branch** to Track it,
  for this repository only. Picking `origin/fix-login` there makes a local `fix-login` and switches
  to it; other repos still detach.
- I open History in the morning. It fetches on its own; `origin/main` has moved, and the graph
  shows the new commits without me thinking of it. On the train the fetch fails: the header shows
  when it last worked, nothing else changes.
- In History I tick `origin/main` and `m1/mac-run/main` only: the graph draws those two lines and
  where they part.
- In `main`, the row shows `↑2`: two commits not on `origin/main` yet. No separate `origin/main` row
  clutters the list.

## Technical

- `RepoBackend.branches()` returns the remote-tracking branches too: per ref its remote (empty for a
  local one), short name, sha, date, subject; a local branch keeps its upstream and gets ahead and
  behind counts (`%(upstream:track)`). In both backends: `LocalBackend` runs `for-each-ref` over
  `refs/heads` and `refs/remotes` (skipping each `refs/remotes/<r>/HEAD`), and the relay's
  `nvimos.git.branches` (`../nvimos-relay`, committed there on its own) does the same. An older
  relay without remotes: the sections are simply empty
- `Branch` gets `remote` and `ahead` / `behind`; callers that want local branches only (`merged`,
  the stack, the Tasks branch links) filter on `remote.isEmpty`, so nothing else changes meaning
- a new `RepoBackend.fetch({String? remote})` (`git fetch --prune`, `--all` without a remote), in
  both backends; it raises on failure, the caller decides how to show it
- `CheckoutHow` stays the guard for uncommitted changes; a detached checkout is
  `checkout(sha, how:)`, a tracking one `git switch --track <remote>/<name>` (with the same guard)
- `graph()` takes the refs from the History filter as `revs` (it already accepts them); the default
  stays `--branches` plus `origin/main|master`; `--decorate-refs=refs/remotes` (every remote) in
  place of `refs/remotes/origin`, in both backends
- History's fetch timer lives in its state (`lib/state/history.dart`), started when the mode is
  shown and stopped when it is hidden (the shell already tells modes when they are shown); a fetch
  is a background run, one at a time, and a refresh follows only when a ref moved
- the picker is one widget for both views, built from data: sections from `Branches`, rows through
  a builder; the open sections and the filter live in a small state object a test can drive. The
  rows follow the UI rules (pointer cursor, tooltip, label is part of the control)
- the settings are two `Prefs` keys with a per-repository override, read through one helper so a
  third setting of the kind costs nothing
- keys: the fetch key in the picker, and the History filter's key, go into the handler, `keyTable`
  (`lib/ui/help_view.dart`) and the Keys table in `PLAN.md`
- tests: a test repo with a bare remote (`makeRepo()` plus a second one as `origin`, both through
  `keepForCleanup`) for branches with remotes, fold, fetch and the detached and tracking switch;
  a widget test for the sections (open, close, filter opens a match); History's timer on the fake
  clock (`pump(5 minutes)`), with the backend's fetch counted
