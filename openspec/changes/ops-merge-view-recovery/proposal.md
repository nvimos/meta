# ops: the merge view cannot get stuck

Status: Approved (Project Director, 2026-12-21), from a bug report of 2026-12-21.

## Why

The merge view is where a conflict is resolved, so a state it cannot leave costs the whole merge.
In one session the view kept showing the conflict unresolved after an agent in a terminal had
resolved and added the files, then abort failed with permission errors, and the view stayed on the
dead merge even after the Active Directory was switched to the main checkout: only restarting the
app brought it back. The worktree folder was left empty but undeletable ("Device or resource
busy"). None of that is acceptable.

This is the state and recovery side of the merge view; the look and the UX are in
`ops-merge-view-rethink`.

## What the user reported (attached, verbatim)

> I was working on resolving a commit or like a conflict in a merge. And I decided that I want to
> ask an agent for it. So I went to a different terminal. I asked an agent to resolve the
> conflicts, which they did. And the files were committed or added.
>
> and then I went back to the UI, and the biggest issue is that it had not detected the changes.
> It was still stuck in the resolve view, and the files had been not resolved. I went to the merge
> work-free, by the way, like the dedicated one. And so later, when I clicked, when I decided let's
> try and click aboard. I got a bunch of messages. Notifications about permission denied.

The notices, verbatim:

```
2026-12-21 14:40:32  git worktree: error: failed to delete 'C:/Users/jazzo/AppData/Local/Temp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout': Permission denied (nvimos: git worktree: error: failed to delete 'C:/Users/jazzo/AppData/Local/Temp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout': Permission denied)
2026-12-21 14:41:02  Ops does not run git hooks (post-checkout, post-commit, post-merge, pre-push); to run them, commit in Neovim or a terminal (hooks in C:/Users/jazzo/AppData/Local/Temp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout/../../../../../../.git/hooks)
2026-12-21 14:41:03  PathAccessException: Deletion failed, path = 'C:/Users/jazzo/AppData/Local/Temp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout' (OS Error: The process cannot access the file because it is being used by another process, errno = 32) (PathAccessException: Deletion failed, path = 'C:/Users/jazzo/AppData/Local/Temp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout' (OS Error: The process cannot access the file because it is being used by another process, errno = 32))
```

> So it was detecting that something else was like in the folder and I guess the agent
> application was running there. It was open code and I clicked abort. I went to the other modes
> but the merge view is still stuck in the pull request view. I even changed the active directory
> to the main checkout but the merge view is still showing that unresolved process which is
> problematic. essentially the UI is stuck in a state and it's kind of impossible to get out of it
> I think I will have to restart the application to get it back to normal this is not acceptable

The folder afterwards, verbatim:

```
$ rmdir /tmp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout
rmdir: failed to remove '/tmp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout': Device or resource busy

$ ls /tmp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout

$ ls /tmp/nvimos-ops/nvimos-ops/merge-PR-merge-view-layout -a
./  ../
```

## What happens today (read from the code, 2026-12-21; reproduced in a temp worktree at `9ec2cf7`)

- No merge-view state watches the merge worktree. `LocalBackend.watch` watches the main
  root only. In a real-git test: an edit in the merge worktree raised no event; an external
  `git add` there raised one `git/changed` event (`paths: []`, `index: true`; the worktree
  index lives under the main repo's `.git/worktrees`) and `Session.gitChanged` bumped, but
  neither `ConflictController` nor `MergeViewState` listens to it. `current.unresolved` and
  the loaded view stayed stale, and a stale `MergeViewState.save()` overwrote the external
  resolution with conflict markers.
- `abort` (`lib/local/merge_beside.dart:903-907`) runs `merge --abort` and drops the merge,
  which ends in `_removeWorktree` (`:82-87`). With the merge folder held as another
  process's working directory on Windows:
  - `git worktree remove --force` exits 255 (not 128), after deleting the folder's contents
    and unregistering the worktree; `_run` (`:83`) throws `GitException` ("nvimos: git
    worktree: error: failed to delete ...: Permission denied") before `prune` or
    `deleteSync`. The folder is left empty and the worktree is already unregistered, not
    kept; `_dropMerge` never reaches the branch delete.
  - a second abort while still held gets through `merge --abort` (exit 128, accepted) and
    `worktree remove` (exit 128, "not a working tree", accepted), then `Directory.deleteSync`
    (`:86`) throws the raw `PathAccessException` (errno 32) in the report. That is where the
    two different notices came from.
  - after the holder exits, a retry removed the empty folder and returned success (in this
    environment the empty folder read `main` from the user's home git repo; outside a repo the
    same path fails at `branch --show-current`, by code trace). The first failure already left a
    dead merge.
- Abort when the folder is already gone throws a raw `ProcessException` from
  `git config --list` in `GitCommand.preflight` (missing `cwd`), not a `GitException`;
  `current` stays and the worktree remains listed as prunable.
- An empty folder that cannot be removed is a Windows fact: a process that has it as its
  working directory or an open handle keeps it ("Device or resource busy" in Git Bash).
  The repro used an external process; Ops' own file handles were not tested.
- The view is not reset by the failed abort: `ConflictController._action`
  (`lib/state/merge_conflict.dart:257-263`) returns before `current = null`, and
  `DiffPrefs.layout` stays `conflict`. `Session.conflicts` is `late final`
  (`lib/state/session.dart:156`) and is not cleared in `Session._drop` or `openFolder`;
  the shell's `_resetForNewBackend` resets mode states but not `Session.conflicts.current`
  or `diffPrefs.layout`. Both modes show `ConflictPane` from the shared layout and
  controller (`lib/ui/pr_view.dart:237`, `lib/ui/changes_view.dart:502`), and `ShownStack`
  keeps them mounted across mode switches. A state test confirmed both survive `openFolder`
  to another repository.

## What it should do

- Detect outside changes: the merge worktree is watched (or re-read on git hints, focus, mode
  switch and directory change), so a file resolved and added in a terminal shows resolved in
  the view, and the view never offers add on a file git already counts resolved. A stale view
  does not save over a file that changed outside it.
- Abort is all-or-nothing and retryable:
  - the worktree removal retries with a short backoff;
  - `git worktree remove` already empties and unregisters the folder before its rmdir fails
    (exit 255), so a failed abort never leaves a half-deleted folder: check the folder and
    worktree registration, handle a missing folder before running git, and never
    `deleteSync` a folder git still has registered;
  - if it still fails, the merge stays abortable and the error names the folder and, best
    effort, what holds it, with no raw `PathAccessException` or `ProcessException`;
  - the dialog offers "retry" and "leave it", and the merge stays abortable later.
- Never stuck: a failed abort shows an error state with a way out, not a dead view;
  `Session.conflicts.current` and `DiffPrefs.layout` are cleared on a backend switch and a
  dead merge is dropped on leaving the mode or changing the Active Directory.
- The empty folder is removed once the holder is gone; a folder that cannot be removed is
  reported once, not as a flood.

## Open questions

- Should Ops hold a lock (a file in the worktree, or the worktree's gitdir) that a second agent
  respects, or is that the user's to avoid?
- Watcher or polling of the merge worktree (it is on temp, often a RAM disk)?
- How far to go in naming the holder: a handle search (`openfiles`, Resource Monitor) needs
  elevation; a plain retry plus the message may be enough.
- A "force reset" action that clears the view's state without removing the worktree, for the
  case that is already broken?
- Should a stale view refuse to save when the file changed on disk since it was loaded
  (stat or hash), or always trust the view? A stale save overwrote an external resolution in
  the repro.
- Does the fix belong in `LocalMerge` only, or also in the relay backend's merge flow?

## Tests this would need

- The merge worktree changes under the view (a file resolved and added externally): the view
  refreshes to resolved without a restart, and a stale view does not overwrite it.
- Abort while the folder is held (the test holds a handle): the abort fails with a readable
  error, no half-deleted folder or raw `PathAccessException`, the view is still usable, and a
  retry after the release succeeds.
- Abort with the folder already gone: no error, the merge dropped (today: raw
  `ProcessException`).
- Switching the Active Directory or leaving the mode drops the dead merge view (today:
  `Session.conflicts.current` and `DiffPrefs.layout` survive).
- A folder left empty by a failed abort is removed on the retry, or reported once.

## Recommendation

Fix the recovery first (abort must never half-delete or trap the view), then the refresh
(watching the merge worktree, and guarding a stale save), then the UX of the error state in
`ops-merge-view-rethink`.
