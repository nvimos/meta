---
id: TASK-251
title: 'ops: the home folder stays snappy: Add and Ignore moves, status refreshes, a profile run on it'
status: Needs Test
assignee: []
created_date: '2026-12-02'
labels:
  - project:ops
  - performance
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 251000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26). Follows TASK-250, which stopped
the History reloads.

ops, with my home folder open (a dotfiles repository): it is better since TASK-250, but Add and Ignore
is still slow. Stepping through the file list with the wheel (toggle on) or with Up / Down lags
noticeably.

The UI timings of that session (`make timings which=1`, 2026-12-02 22:16, a `make live` debug build,
so roughly 5-10x a release build):

- `addIgnore.move/paint` n 149, p50 115 ms, p95 196 ms, max 1.7 s: one cursor step, key to frame;
  the budget is one frame (16 ms)
- `status.refresh` n 25 in a few minutes, p50 2.8 s, p95 22 s, max 25 s: `git status` on the home
  folder takes about 3 s even from a terminal, and still runs often (apps write `.claude.json`,
  `.bash_history` and other files git doesn't ignore)
- `browse.scan` 42 s, `changes.refresh` 6.7 s, `pr.refresh` 7.5 s, `history.refresh` 3.9 s
- `shell.railClick/tap` p50 435 ms, `/paint` 562 ms

The folder: 1,488 rows with all untracked files listed (`git status -uall`), 120 tracked files.

Suspects, to be confirmed by measuring, not by guessing:

- a move notifies the whole `AddIgnoreState`: the header, the filter and the list rebuild, and
  `_items` walks all 1,488 rows per build; each section header counts its rows with
  `rows.where(...)` on build (`lib/ui/add_ignore_view.dart`). Tasks solved this with a selection
  `ValueNotifier` (see CLAUDE.md, Performance)
- the preview follows the cursor: every step loads and renders the next file (`_loadPreview`); a
  large or rendered file (Markdown, HTML) costs a frame or more
- `status.refresh` running every few seconds: a 3 s `git status` that keeps the backend busy while
  the keys wait on it, and every result rebuilds the list

What we have for measuring: `UiTiming` spans and `make timings` (per action, p50/p95), `make snappy`
and `make snappy-app` (Tasks only, on a snapshot), and the CPU-profile recipe in CLAUDE.md (_For
future Flutter projects_, Profile). Nothing yet measures Add and Ignore, or a folder this size.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a profile build (or a profiled widget test) of Add and Ignore over a folder like home says where a move's time goes
- [x] #2 a cursor move in Add and Ignore rebuilds the moved rows and the preview, not the header, filter and list; a test pins it (rebuild count or `identical` derived data)
- [ ] #3 `addIgnore.move/paint` p50 under 16 ms in a profile build with ~1,500 rows
- [x] #4 the preview doesn't hold up the cursor: a step paints first, the file loads after (or is skipped while keys repeat)
- [x] #5 status refreshes on a slow repository don't stack: at most one runs, the next waits for it, and a burst gives one
- [x] #6 a fixture or snapshot with ~1,500 rows joins the snappy checks for Add and Ignore
<!-- AC:END -->

## Notes

- 2026-12-04, the user's hands-on check: the cursor keeps up, but the preview waits too long (it
  showed nothing until 120 ms after the key was let go; the same with the wheel). "I'd rather use
  more memory for a buffer to preload."
- Built on ops branch `PR-add-ignore-preview-speed` (`7ae4d43`, not merged): `PreviewState` keeps
  what it read (500 files / 32 MB of file bytes, checked against a `stat` per show, so an edit is
  read again), the view reads 12 rows ahead and 4 behind, a stored file draws in the step, a miss
  keeps the old preview dimmed and loads at most every 40 ms while the key is held. Widget test on
  real files (`test/add_ignore_preview_speed_test.dart`): 1 of 20 held steps showed its own file
  before, 20 of 20 after; the resting file 113 ms after the last step before, at once after.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] home folder, Add and Ignore: hold Down for a few seconds, the cursor keeps up with the key
- [ ] the same with the wheel, toggle on
- [ ] leave it open for a few minutes while other apps run: the list doesn't stutter
