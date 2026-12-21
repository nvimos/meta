# Tasks

## 1. Reproduce and pin

- [x] 1.1 a test where the merge worktree is changed outside Ops (an edit, and a file
      resolved and added by another process): the view shows it resolved, add is not
      offered for it, and a stale view does not overwrite it (today: no event for the edit;
      `git add` raises `git/changed` with `paths: []`, `index: true` from the main watcher,
      but the controller and view stay stale and a stale save writes markers back)
- [x] 1.2 a test that holds the worktree folder (an open handle or working directory) while
      abort runs: the abort fails with a readable error, no half-deleted folder, no raw
      `PathAccessException`, the worktree is usable for a later abort, and a retry after the
      release succeeds (today: `git worktree remove` exits 255 after emptying and
      unregistering the worktree; a second abort throws `PathAccessException` from
      `deleteSync`; a retry after release removes the empty folder here)
- [x] 1.3 a test that leaves a dead merge and switches the Active Directory: the merge view
      is dropped, not kept on screen (today: `Session.conflicts.current` and
      `DiffPrefs.layout` survive `openFolder`)
- [x] 1.4 a test that aborts when the worktree folder is already gone: no error, the merge
      dropped (today: raw `ProcessException` from preflight, worktree left prunable)

## 2. Abort is all-or-nothing and retryable

- [x] 2.1 `_removeWorktree` (`lib/local/merge_beside.dart:82-87`): do not trust exit codes
      `{0, 128}` (`git worktree remove --force` exits 255 on a held folder and has already
      emptied and unregistered it; 128 also means "not a working tree"); check the folder
      and worktree registration, handle a missing folder before running git, retry with a
      short backoff, and never `deleteSync` a folder git still has registered
- [x] 2.2 a failed removal names the folder, leaves the merge abortable later, and shows no
      raw `PathAccessException` or `ProcessException` in the notices; a committed merge's
      branch is not left behind when the worktree removal fails
- [x] 2.3 the conflict view's abort shows the error state with "retry" and "leave it", not a dead
      view

## 3. Detect outside changes

- [x] 3.1 watch the merge worktree (or re-read on git hints, focus, mode switch and directory
      change); note the main watcher sees the worktree index under `.git/worktrees` but not
      edits to worktree files
- [x] 3.2 the file list, the open count and the merge view follow: a file added outside is
      resolved, a merge finished outside closes the view, and a stale view does not save over
      a file changed outside it

## 4. Never stuck

- [x] 4.1 leaving the mode, switching the Active Directory or a reconnect drops or refreshes the
      merge view; clear `Session.conflicts.current` and reset `DiffPrefs.layout` on a backend
      switch; no stale merge is shown
- [x] 4.2 an empty folder left by a failed abort is removed on retry, or reported once

## 5. Follow-ups

- [ ] 5.1 decide on the worktree lock (open question 1 in the proposal)
- [ ] 5.2 the UX of the error state goes to `ops-merge-view-rethink`
