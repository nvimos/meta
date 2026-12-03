# ops: branches from every remote, in every branch picker and in History

Tags: ops, git, ui
Status: Open proposal (TASK-257 backend, TASK-259 picker, TASK-260 Changes + settings, TASK-261 Pull
request, TASK-262 History filter, TASK-263 History auto-fetch)

## Why

Every branch list in Ops reads only the local branches (`refs/heads`). The Pull request pickers,
the branch switcher in Changes and the `merged` marks all see what was created or checked out on
this machine, nothing else. History draws the local branches plus `origin/main` (or `master`) and
has no way to choose what it draws.

A branch that exists only on a remote is invisible. A remote can be anywhere: a hosted
repository, a bare repo on a server, another machine over ssh. A colleague's branch on `origin`, a
run branch on the Mac (`m1/mac-run/main`), a branch pushed from another machine: to look at one, I
go to the terminal, fetch, create a local branch, then come back. Comparing against `origin/main` as
it is on the remote, rather than my possibly stale local `main`, isn't possible at all, and nothing
tells me my local `main` has fallen behind.

And remote branches are only as fresh as the last fetch. Fetching by hand is easy to forget, and a
stale `origin/main` quietly gives the wrong picture: a branch looks behind when it isn't, a commit
looks unpushed when it is.

## The idea

Every place that lets me pick a branch offers the branches of every remote, and History fetches on
its own so what it shows is current.

### The picker

One branch list for Pull request (base and head), Changes (the branch switcher) and History's ref
filter. Same sections and rows; only the choosing differs: pick and act (Changes), pick (Pull
request), tick several (History).

- the local branches first, open, as today
- then one section per remote (`origin` first, the others alphabetically), collapsed, its name as
  the header and its URL in the header's tooltip; a remote with no branches to list keeps its
  header
- Right or a click on a header opens it, Left closes it
- a local branch with an upstream shows how far apart they are: `↑2 ↓1` (`%(upstream:track)`), or
  `gone` once the upstream was pruned. These are not the Tasks "ahead of the default branch" counts
- in **Changes**, a remote branch that a local branch tracks folds into that local row: picking it
  there would only mean "switch to the local branch". In **Pull request** and **History** every
  remote branch has its row, a tracked one marked "upstream of main", because comparing against or
  drawing `origin/main` itself is the point
- typing filters across everything, the collapsed sections included, and opens the sections that
  have a match
- F5 fetches the remote whose section has the cursor (on a local row: every remote); a button in
  the picker fetches every remote

### Pull request

Base and head each take any branch, local or remote: head `m1/mac-run/main` against base
`origin/main` compares what is on the Mac with what is on `origin`. Merge and rebase need **both**
sides local (a remote-tracking ref is not something Ops updates); otherwise they are dimmed, with a
tooltip naming the side that blocks. The default base and head stay local, as today.

### Fast-forward when the upstream is ahead

A local branch whose upstream has commits it lacks, and none of its own (`↓3`, no `↑`), is stale. Ops
asks instead of quietly comparing against old data: a bar above the view, `main is 3 behind
origin/main · Fast-forward`, with a close button.

- where: Pull request, for a local base or head; Changes, for the checked-out branch
- when: after a load or a fetch shows the branch behind; a closed bar comes back only when the
  upstream moves again
- a branch that has diverged (`↑2 ↓3`) gets no offer, only its marks: that is a merge or rebase, not
  a fast-forward
- fast-forwarding the checked-out branch uses the same guard for uncommitted changes as a switch

### Changes: switching to a remote branch

Picking a remote branch that no local branch tracks does what the setting **Picking a remote
branch** says:

- **Detach** (the default): check out its commit, detached; no local branch is made. The header says
  `detached at origin/fix-login` (a short sha when no name fits). Tasks branch marks and stack
  features need a branch and are quiet while detached; Help says so
- **Track it**: create a local branch of the same short name that tracks it and switch to it (what
  `git switch <name>` does). If that local name exists already (also: `fix-login` on two remotes),
  refuse with a short message; no existing branch is retargeted
- **Ask**: a small dialog with the local name filled in (editable, a clash shown under the field),
  and Track it or Detach

Uncommitted changes follow the same guard as any switch today: stash or discard, nothing lost
silently. Leaving a detached checkout is picking a branch; no "create branch here" in this change.

### History

- a ref filter: the picker with ticks. The ticks are kept per repository. None ticked, or none of
  the ticked refs there (yet), is today's default: the local branches and `origin/main` or
  `master`. A tick whose ref was pruned stays and draws again when the ref comes back
- the graph names remote refs by their remote, for every remote, not only `origin`; two remote names
  on one commit both show
- automatic fetch while History is shown: once when it is shown, then every 5 minutes. Nothing is
  fetched while another mode is shown. The graph reloads only when a ref moved
- quiet and bounded: no credential or ssh prompt, at most 30 s per remote, remotes in parallel so a
  sleeping `m1` doesn't hold up `origin`. A failure is a dim note in the header (`fetched 14:02 · m1
  unreachable`), never an error pane or a snackbar
- the pickers of Pull request and Changes don't fetch on their own (F5 or the button does); they
  show what the last fetch brought in

### Settings

Two entries in the Settings mode, both with the word **remote** in label or description (settings
search, TASK-258):

- **Picking a remote branch**: Detach (default), Track it, Ask
- **Fetch remotes automatically in History**: on (default), off

Each is set for all repositories, with a box "for this repository only" beside it, the way the rail
can be arranged per project (`ops-rail-per-project`). Unticking the box drops the override.

## Use cases

- I open Pull request, set base to `origin/main` and head to `m1/mac-run/main` (Right on `m1`
  opened its section). The file list shows what the Mac's run has that `origin` doesn't. Merge is
  dimmed: neither side is a local branch.
- In Changes I pick `origin/fix-login`, a colleague's branch I never had. The checkout is detached
  on its commit; the header says so. I had an edited file: Ops asks first, I choose stash.
- In a repo where I always want local branches, I set **Picking a remote branch** to Track it, for
  this repository only. Picking `origin/fix-login` there makes a local `fix-login` and switches to
  it; other repos still detach.
- I open History in the morning. It fetches; `origin/main` has moved, and the graph shows the new
  commits without me thinking of it. On the train the fetch fails: the header says when it last
  worked, nothing else changes.
- In History I tick `origin/main` and `m1/mac-run/main` only: the graph draws those two lines and
  where they part. Next time I open this repo the ticks are still there.
- In the Changes switcher, `main` shows `↑2`: two commits not on `origin/main` yet. No separate
  `origin/main` row there.
- Back from a trip, I open Pull request with base `main`. History fetched; `main` is 3 behind
  `origin/main`. The bar asks; I click Fast-forward and the comparison is against what is current.

## Technical

- `branches()` does not change: it stays local, so every caller that means "my branches"
  (`openTarget`, `merged`, the stack, the Tasks links and inbox, Pull request seeding, History's
  bands) keeps its meaning without an audit
  - it is also called on every git change (`StatusStore`); remote refs and track counts there would
    be a walk over every remote ref per file save, and over the relay a payload that grows with the
    ref count, for data only a picker needs
- a new `RepoBackend.remoteBranches()`: the remotes (name, URL), their branches (remote, the name
  under `refs/remotes/<remote>/` kept whole so `mac-run/main` stays intact, sha, date, subject;
  each `refs/remotes/<r>/HEAD` skipped by its full ref name), and per local branch its upstream with
  ahead, behind or gone. `%(upstream:track)` gives `""`, `[ahead 2]`, `[behind 1]`,
  `[ahead 2, behind 1]` or `[gone]`
  - read when a picker or History needs it, then cached until a fetch or a change under
    `refs/remotes` or `packed-refs` (a push from the terminal moves `origin/<branch>` too); a local
    commit or branch change drops only the track counts
  - the picker builds its rows lazily (a builder list): a remote with thousands of branches costs
    the rows on screen, not all of them
- a new `RepoBackend.fetch({String? remote})`: `git fetch --prune <remote>` per remote, in parallel,
  each killed after 30 s and reported as unreachable; returns which remotes failed and whether any
  ref moved (refs compared before and after); raises only when every remote failed
  - non-interactive: `GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, ssh in batch mode with a
    connect timeout (without replacing a user's global `core.sshCommand`)
  - through the `GitCommand` builder (no hooks: the `reference-transaction` hook fires on fetch),
    with the write-op preflight of TASK-205 extended to fetch: a repository whose own config sets
    `core.sshCommand`, `credential.helper`, `remote.*.uploadpack` or `protocol.*.allow` is not
    fetched; auto-fetch skips it with the note naming the key, F5 shows the usual notice
- the relay (`../nvimos-relay`, committed there on its own): `nvimos.git.remote_branches` and
  `nvimos.git.fetch`; fetch runs through `jobs.lua` (async), never `vim.system():wait()`, or every
  auto-fetch freezes the user's Neovim. An older relay: no remote sections, and auto-fetch turns
  itself off with one note, not a note every 5 minutes
- the picker replaces `RevPicker` (a flat list in a text field, `lib/ui/pr_view.dart`) in Pull
  request and Changes: a row model (header, local, remote) in a small state class with the open
  sections, the filter and the cursor, which tests drive; one widget with a row builder per use
  - key precedence while the list is open: the field keeps the typing; Right / Left on a header row
    open and close it, elsewhere they move the caret; the pane motion rules apply only once the
    picker is closed
  - the rows follow the UI rules (pointer cursor, tooltip, label is part of the control)
- Changes: a detached checkout is `checkout(sha, how:)`; `Branches.current` is null while detached
  (today's detached behaviour for its callers); `Session.switchingTo` is cleared when the switch is
  detached, or the switcher shows `…` for its 15 s wait. Track it is `git switch --track
  <remote>/<name>` with the same `CheckoutHow` guard
- a new `RepoBackend.fastForward(String branch)`, both backends: the checked-out branch with
  `git merge --ff-only @{upstream}` (behind the `CheckoutHow` guard), any other with
  `git fetch . refs/remotes/<remote>/<name>:refs/heads/<branch>` (git refuses a non-fast-forward);
  offered only when `behind > 0` and `ahead == 0`
- Pull request stores base and head as shown (`main`, `origin/main`) and passes git the full ref
  (`refs/heads/...`, `refs/remotes/...`), so a local branch named like a remote one stays apart
- History: `graph()` takes the ticked refs as `revs` (it already accepts them);
  `--decorate-refs=refs/remotes` in place of `refs/remotes/origin`, in both backends; the remote
  names go into `graphLabels` (today only `origin/` is remote) and `HistoryGraph.build`, so a remote
  tip is never drawn as a local band
- History's timer lives in its state (`lib/state/history.dart`). The shell keeps hidden modes built
  (`IndexedStack`) and tells no mode it is shown, so `_setMode` and the initial mode call
  `HistoryState.active(bool)`. One fetch at a time; a fetch that finishes after History was hidden
  updates the note but doesn't reload the graph
- settings: one small per-repository value helper in `Prefs` (a global value, an optional override
  per repo), used by both settings and the History ticks; not the string-list `projectRails` map of
  the rail
- keys: F5 and Right / Left in the picker, the History filter's key: in the handler, `keyTable`
  (`lib/ui/help_view.dart`) and the Keys table in `PLAN.md`
- tests: a test repo with a bare remote and a second remote (`makeRepo()`, `keepForCleanup`) for
  the remote list, the track shapes, fetch (moved, unmoved, one remote down, a hung remote killed),
  the hostile-config skip, detach and track (with the name clash); widget tests for the sections
  and the fold in Changes only; History's timer on the fake clock (`pump(5 minutes)`), no tick
  while hidden, auto-fetch off after an older relay; `StatusStore` never calls `remoteBranches()`

## Reviews

Grog 4.5, Deep Seek 4.1 and Mistral Vibe reviewed the first draft (2026-12-03). Taken: the six
slices; merge needs both sides local; detach as a shell state (null `current`, `switchingTo`); the
two meanings of "ahead"; refuse on a Track it clash; fold only in Changes; graph labels and bands for
every remote; an explicit active signal for History; per-remote fetch with a bound and a moved-refs
report; a generic per-repo pref; the picker as a rewrite; the track shapes; section order, URL,
headers kept; remote refs cached until they move, not only cheaper per ref. Done differently: remote
refs as their own call instead of a `localBranches` filter on every caller (no caller changes, no
status cost); the fetch trust question answered by TASK-205's preflight; pruned ticks kept rather
than dropped.
