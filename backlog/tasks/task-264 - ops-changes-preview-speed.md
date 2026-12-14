---
id: TASK-264
title: 'ops: the Changes diff shows at once when the cursor moves; the previews are snappy'
status: Needs Test
assignee: []
created_date: '2026-12-04'
labels:
  - project:ops
  - performance
  - changes
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 264000
priority: medium
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26). In `make show-files` (the
home-folder fixture), stepping through the Changes file list shows each file's diff (Unified and
Split) only after a visible wait. It should feel like text thrown on the screen.

What was found (2026-12-04), before any buffer:

- the recorded `changes.diff` span: n 115, p50 450 ms, p95 853 ms, max 937 ms; on top of it the
  fixed 120 ms debounce (`ChangesState.diffDelay`) before every request
- every git process is expensive on this machine: in the fixture repo `git --version` alone took
  about 550 ms, a one-file `git diff` 450-770 ms (measured while tests ran beside it, so high, but
  the order of it holds)
- an untracked file (most of the home folder) costs three processes in
  `LocalBackend.diffFile`: `git diff` (empty), `git status --untracked-files=all -- <path>` to learn
  what the status store already knows, then `git diff --no-index /dev/null <path>`
- `ChangesState.select` sets `diff = null` and notifies the whole state: each step rebuilds the
  lists as well as the diff, and the pane goes blank before it fills
- Add and Ignore: its moves paint in 41 ms p50 (TASK-251); its preview reads the file itself, no
  git, but has no timing span of its own

The plan, cheapest first, each measured with `changes.diff` and `make snappy`:

1. no git for an untracked file: the status row says it is untracked; read the file (size-capped,
   binary sniffed) and build the all-added diff in Dart. Three processes become none
2. one process for the whole list: `git diff` and `git diff --cached` once each for every changed
   file, split per file (`parseDiff` already does), kept in a cache keyed by path and side; the
   watcher's changed paths (`Session.changedPaths`) and an index change drop just those entries
3. a hit shows at once, with no debounce; only a miss waits and asks for the one file
4. the selection gets its own notifier (as Add and Ignore and Tasks did), so a step rebuilds the
   highlight and the diff pane only; the old diff stays, dimmed, until the new one is there
5. a prefetch window, the user's ring-buffer idea: the files around the cursor in both directions,
   loaded ahead, the far side dropped as the cursor moves. Only needed where (2) is too big to
   hold (thousands of changed files, huge diffs): cap the cache by bytes, the window size a setting
   only if a fixed one proves wrong
6. the relay: the same batching in `nvimos.git` (one call for every file's diff), so Neovim mode
   gains too

## Checks

- [x] untracked: the diff from the file, no git; binary and oversize files say so
- [x] the batched diff cache, invalidated per path by the watcher and the index
- [x] a hit draws without the debounce; a miss loads the one file
- [x] the selection notifier; the old diff dimmed until the new one comes
- [x] the prefetch window and its cap, if (2) does not cover the fixture
- [x] the relay's batched call; an older relay degrades to one file per call
- [x] spans: `changes.diff` (hit / miss), `addIgnore.preview`; a `make snappy` gate on steps

What was built (2026-12-04):

- a step in the snappy test: 288 ms p50 before, 92 ms after (the new diff's lines; the lists
  are not rebuilt), 47 ms on the Mac; a wheel step 16 ms there. The snappy gate "a move rebuilds
  no headers or folder rows" is a real gate for Changes now (Pull request still pending)
- untracked files: read by Ops, no git; over 1 MB or not a plain file still go to git. Binary as
  git decides it (a NUL in the first 8,000 bytes)
- the cache: each side's batch after every status change, single files as loaded, at most 400;
  a batch over 200,000 lines is not kept. Renames stay out of it: the whole-tree diff pairs the
  old and new path, the one-file diff the hunk actions use does not
- read ahead: three files each way around the cursor, the way it moves first; tracked files wait
  for their batch
- the window size stays fixed (3): the batch covers the tracked files of the fixture, so no
  setting was needed
- relay: `nvimos.git.diff_all`; an older relay answers "a nil value", Ops loads one by one
- spans: `changes.diff` (a miss), `changes.diff.hit`, `changes.diffAll`, `addIgnore.preview`

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `make show-files`, Changes: hold Down through the list: every diff appears with the step,
      Unified and Split
- [ ] edit a file in an editor while it is shown: its diff updates, the others stay instant
- [ ] Add and Ignore in the same repository: the preview keeps up with held arrow keys

Checked 2026-12-14 (Ops `13e06bd`): `test/changes_step_preview_test.dart` holds Down through 8
changed files on real git, Unified and Split, and each step shows its own diff; dropping the
diff-cache hit made it fail. Not the `make show-files` window run.
