# Clean up the work of the last two weeks

Tags: maintainability, tests, ops
Status: Proposed and started (the user asked for the review, the tasks and the work, 2026-12-22).

## Why

From 2026-12-08 to 2026-12-22 Ops got 253 commits: the merge view, the History lanes and the
questions that keep local files from being lost. The review of that work found no fault in what it
does. It found tests that wait for nothing, tests that fail on a slow machine without a cause in
the code, and two files that are too large to read in one go.

What was measured (this machine, `make test-times` and the runs of 2026-12-22):

- 24 cases tagged `integration` set their own limit of 30 to 90 s, below the tag's 160 s. When Git
  started slowly (0.4 to 1.4 s per process) they timed out. One timeout then failed every later
  case of the file, because the test binding does not recover: 8 failures from one cause in
  `losing_files_test`.
- `losing_files_test`, `losing_rebase_test` and `losing_work_test` wait on a condition that is
  always false, so every such wait takes its full 3 s.
- `merge_view_trials_test` spends about 70 s before its first case: 19 repositories, about 14 Git
  processes each, one after the other.
- `history_resize_timing_test` draws 4 x 60 frames (46 s) in every `make test`. The times are
  printed, not judged; what it checks holds after a few frames.
- `history_view_test.dart` has 1,794 lines and takes 79 s on one worker, while the others are idle
  at the end of a run.
- `lib/local/merge_beside.dart` has 1,058 lines and one class with about 50 methods. It is not on
  the file budget list. `LocalBackend` grew from 837 to 924 lines, though it is on the list.
- Four shell tests hold the same `settle` and `mount` helpers, copied.

## What I do and see

- I run the integration tests while something else is busy. They take longer, and they pass. A red
  case is a fault.
- I run `make test` and it ends sooner, with the same checks.
- I look for how a merge takes my unsaved changes along. I open the file about stashing, not a file
  with everything about merging.

## The changes

1. The limits below the tag's go (TASK-427).
2. Waits end when the thing waited for is there; fixtures are built side by side and with fewer
   processes; the resize test draws the frames its checks need (TASK-428).
3. `history_view_test.dart` is split by subject, over one shared support file (TASK-429).
4. The copied shell helpers become one support file (TASK-430).
5. `merge_beside.dart` is split by concern into parts, as `workspace.dart` was; no behaviour
   changes (TASK-431).

Every check that exists now exists afterwards: the number of cases is counted before and after.

## Not in this change

- The 149 lines of `_scan` in `lib/local/browser.dart`: it works, it is covered, and nobody is
  changing it now.
- New splits of `LocalBackend`: TASK-276 holds that work.
- Speeding up Git itself. Why processes start slowly here now is not known; other programs ran at
  the same time (an archive being unpacked, a build).
