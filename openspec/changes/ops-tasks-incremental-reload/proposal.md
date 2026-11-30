# ops Tasks: watch the planning folder, reload only what changed

Status: Needs Test, for TASK-236. Built and merged 2026-11-30 (ops `67a75d9`, with the watcher
commits in `d43a94b` and the search pass in `2ba2a5f`); the tests pass. Left: the relay path not
tried against a real relay, the Linux watcher, and the hands-on look (5.5, 5.6, Verify).

## Why

Switching facets in the Tasks mode (Inbox, Open, a status, a label) is slow, worst with a filter
typed in. The switch itself only filters and sorts tasks that are already in memory: the workspace
keeps every planning file's lines and a parsed `Task` / `Change` per file, and a facet switch reads
no file. What reads files is the reload around it, which runs far more often and costs far more than
it should, in both backends.

**The local backend** (no Neovim, the everyday mode):

- `RepoWatcher` (`lib/local/repo_watcher.dart`, a recursive `Directory.watch`) watches the opened
  repo and its git dir only. The planning usually lives elsewhere: `.nvimos` in `nvimos-ops` names
  `../nvimos-meta/`. Nothing watches that folder, so a task edited there (by hand, or by an agent
  ticking boxes) gives Ops no signal of its own
- every index or ref change of the opened repo (a stage, a commit, a worktree's index moving, an
  agent's `git` call) arrives as a change without paths, and the Tasks mode treats "no paths" as
  "reload everything": it lists and reads all planning files (717 in `nvimos-meta` on 2026-11-28)
- so the task list is refreshed by the wrong signal: often while nothing in the planning changed,
  and not at all when only the planning did

**The Neovim backend** has the same reload: the relay watches the planning folders (libuv
`new_fs_event` in `nvimos.domain.git`) and sends the changed paths, but Ops ignores them, and hints
without paths (Neovim gaining focus, a shell command, gitsigns while typing) reload everything too.

`make timings` on 2026-11-28: `tasks.load` ran 81 times in 6 sessions, p95 38 s, max 63 s. Each load
also asks git for the branches and counts commits ahead per linked branch, compares all files with
the old text, re-parses the changed ones and rebuilds the sidebar, the list and the detail at its
end. A facet switch that lands while a load processes its answer waits for it on the UI thread.

## The idea

Keep the model in memory, as now; watch the folder the planning is in; let a change cost what it
changed.

- the local backend watches the planning folders where they are (`backlog/`, `openspec/`, `legacy/`
  under the tracking root), next to the repo watcher, and reports the changed planning paths
- a change with planning paths reads only those files, patches them into the in-memory files and
  re-parses only them; a file that is gone is dropped
- a change without planning paths (index, refs, focus, gitsigns) reads no planning file; refs and
  index refresh only what depends on them: the branch list and the commits-ahead counts
- a full load stays for the cases where the watcher can't be trusted: opening a repo, a change of
  the tracking folder (`.nvimos` edited), a watcher that fails or reports an overflow, and a
  refresh by hand
- the watcher sits behind `RepoBackend`, so the Tasks mode doesn't care which backend it talks to:
  the local backend's Dart watcher, the relay's libuv watcher for Neovim
- Windows now; the watcher is written so Linux can follow (Dart has no recursive watch there: one
  watch per directory, as the relay does)
- the search goes through text computed once per task, and the query is lowercased once
- a facet switch gets a timing span and a snappy check, so "slow" becomes a number and stays fixed

## Use cases

**Switching facets while an agent edits tasks.** I have `nvimos-ops` open in local mode, type `pdf`
in the filter and click through Open, In Progress and the `ops` label while a background job ticks
boxes in `task-194 - ops-pdf-preview.md` in `nvimos-meta`. Each click moves the list at once. When
the job saves the file, the planning watcher reports that one path; Ops reads it, re-parses
TASK-194 and the row updates. The other 716 files are not touched, and no spinner shows.

**Committing in the app repo.** A fork commits in a worktree of `nvimos-ops`, and I stage a file in
the Changes mode. The index and refs move. The Tasks mode refreshes the branch list and the ahead
counts (a linked branch may have a new commit) and reads no planning file.

**A pull in the planning repo.** `git pull` in `nvimos-meta` from a terminal brings 30 changed task
files. The planning watcher reports them in one burst; Ops reads 30 files.

**The Neovim backend.** Connected to Neovim, I edit a proposal there; gitsigns fires and Neovim
gains and loses focus. None of it reloads the Tasks mode. When I save, the relay's hint names the
file and only it is read again, unsaved text included, as now.

**Something got out of step.** I suspect the list is stale (a network drive, a watcher that missed
an event). A refresh by hand does a full load, as every signal does today.

## Technical

### Where the time goes

- `Workspace._onGit` (`lib/tasks/workspace.dart`): `relevant` is true for an empty `paths`, and any
  relevant signal starts `load()` after 200 ms
- `Workspace.load`: `b.tracking()`, `b.listFiles(dirs)` and `b.readFiles(all wanted)` every time,
  then `_invalidate` (a `listEquals` per file), `_rebuild` (`tasks.rebuild`, p95 69 ms),
  `b.branches()` and `_countAhead()` (git per linked branch), and two `_notify()` calls
- `LocalBackend.watch` (`lib/local/local_backend.dart`) turns `RepoWatcher.changes` into `git
  changed` events with `paths` relative to the repo root; planning paths in another repo never
  appear; refs and index changes carry `paths: []`
- `TaskBrowser.go` (`lib/tasks/browser.dart`): `notifyListeners()`, so `rows()` and the sidebar's
  `_navCached` are rebuilt; there is no `UiTiming` span on it today
- the relay: `lua/nvimos/domain/git.lua`, `watch_dir(dir, planning_file, 'files', sub .. '/')` per
  planning folder; reasons `files`, `write`, `gitsigns`, `shell`, `focus`
- to split before building: how much of a 38 s load is reading, how much is git (branches, ahead)
  and how much is the UI after it; a span per step (`tasks.load/read`, `tasks.load/git`)

### The planning watcher behind the backend

- `RepoBackend.planningChanges()`: a stream of `PlanningChange` (paths relative to the planning
  root, or `all` after an overflow, a failure or a restart of the watch)
- `LocalBackend`: a `PlanningWatcher` (`lib/local/planning_watcher.dart`) on each planning folder
  under the tracking root, `Directory(dir).watch(recursive: true)` on Windows, the same debounce
  and burst cap as `RepoWatcher` (150 ms, 1 s); when the planning is the repo itself, the repo
  watcher's paths under the planning folders serve and no second watch is started
- a watch that errors or closes reports `all` and is started again; the tracking folder changing
  (`.nvimos` edited) restarts it
- Linux later: one watch per directory, new directories armed as they appear (as the relay's
  `watch_dir` does); the interface is the part that has to fit now
- `NvimBackend`: built from the relay's `git changed` events that carry `files` / `write` paths

### Incremental load

- `Workspace.loadPaths(Set<String> paths)`: `b.readFiles(paths)` plus the mtime per path, then
  `_files[p] = lines` or `_files.remove(p)`, `_forget(p)`, `_rebuild()`, one `_notify()`
- a path under a change folder re-parses the change (as `_forget` already does);
  `backlog/config.yml` re-reads the statuses and projects
- `_onGit` no longer loads planning files: refs or index changes refresh `branches` and
  `_countAhead` only; planning paths come from `planningChanges()`
- edits made by Ops itself keep working as now (`_ownWrites`, `_editedAt`)

### Search and facets

- `Task.searchText` and `Change.searchText` as `late final` (lowercased `id title labels`); the
  query lowercased once in `setQuery`
- a `tasks.go` span with `markPainted()` (facet switch to painted frame), `tasks.query` for a
  keystroke in the filter
- the snappy checks (`test/tasks_snappy_test.dart`, `make snappy-app`) get a facet switch with a
  query typed

### Tests

- `PlanningWatcher`: a file written in a temp planning folder outside the repo arrives as one
  change with its path; a burst of 30 writes is one change; the watch is cancelled in a tear-down
  and the folder goes through `keepForCleanup`
- `loadPaths`: one changed task file re-parses only that task (the other `Task` objects stay
  `identical`), a removed file drops its task, a changed `config.yml` updates the statuses
- `_onGit`: an index or refs change reads no planning file (a fake backend counts `readFiles`
  calls) and refreshes the branches

## Decisions (2026-11-28)

- build now, not measure first: the cause is visible; the spans (`tasks.go`, the load split) go in
  with the work and confirm it after
- local mode first: the user's everyday backend is local; the Neovim backend follows the same rules
- the watcher is Dart's `Directory.watch` (as `RepoWatcher`), no new dependency; Linux later
- safety net: on an index or refs change of the opened repo, a stat check compares every planning
  file's mtime with the one in memory (no file reads) and reads only those that moved
- refresh by hand: a key (a free one, into the handler, `keyTable` and PLAN.md's Keys table) and a
  refresh button by the project name (pointer cursor, tooltip), both a full load
- a periodic stat scan every 5 minutes, the same check as the safety net, so a dropped event in a
  quiet repo is caught too

## Open questions

- which key refreshes (checked against the Tasks keys and the shell's at build time)
