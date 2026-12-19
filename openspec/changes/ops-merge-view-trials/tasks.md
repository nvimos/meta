# Tasks

## 1. Rounds

- [x] 1.1 fixtures and the trial test (`tool/merge_fixtures.dart`, `test/merge_view_trials_test.dart`)
- [x] 1.2 round 1: combine line by line, keep the final newline
- [x] 1.3 round 2: Vibe's adversary fixtures; combine aligned with the base; CRLF kept
- [x] 1.4 Meld opens on the base with `--auto-merge`, as git's mergetool does
- [x] 1.5 DeepSeek's grade: no double CR on save, a missing side has no say, a side's block stays together
- [x] 1.6 the window case `verify-merge-view-combine` passes in the real window (verified on
  `8f4c5f4`, `results/verify/merge-view-trials/report-12.md`)
  - it found that the merge panes never took the keyboard: Alt+C did nothing until a click into a
    result line; they now take it when a file opens and on a click in a row
- [x] 1.7 the fixtures are four small made-up projects (todo app, bakery website, backup script, CI
  setup), not a/b/c lines, so a case is recognised at a glance (the user, 2026-12-10)
- [x] 1.8 `data_loss_test` "Merge again after a restart keeps the resolved conflicts…" failed on
  `main` and on this branch alike: since rerere was switched on for merges (`778a1b8`), starting
  over after a committed merge replayed every old fix, git exited 1 with nothing unmerged, and the
  start reported it as a failed merge. The start now forgets what rerere replayed and puts the
  markers back (`d4f175c`, on main)

## 2. Meld verification

- [x] 2.1 the result column shows no conflict markers (built 2026-12-10, `1c9f0d5`; the trial test
  checks every fixture, the window case's screenshots show it)
  - decided by the user, 2026-12-10: the middle (result) column of the merge view does not show
    `<<<<<<<` / `|||||||` / `=======` / `>>>>>>>` for an open conflict; ours and theirs are already
    the left and right columns, the markers only repeat them
  - what Meld does (searched 2026-12-10): started by git's mergetool with `--auto-merge`, the middle
    pane holds the base with the clean changes merged in; an open conflict is the base's lines,
    highlighted, never markers. Markers show only when Meld opens git's marked file as the output
    without auto-merge (what Ops did before round 1.4)
  - the arguments for keeping them, weighed: the file on disk keeps the markers while a conflict is
    open, so git and `mergeAdd` still see it unresolved, and the column showed exactly what would
    be saved; neither needs the markers on screen: the column marks the open conflict by its colour
    and its buttons, and the save step can still write markers for a conflict nobody picked
  - so: the result column shows an open conflict as the base's lines (empty when the base had none)
    in the conflict colour, with the pick buttons; what is written to the file is unchanged
  - check: the window case reads the result column's text before a pick and finds no marker line;
    the trial test still finds the markers in the saved file of an unpicked conflict

## 3. Layout and wrapping (found 2026-12-19)

- [ ] 3.1 the three panes line up, the hunk band is drawn right, the head follows the merge, and the side panels give the width back (TASK-418)
