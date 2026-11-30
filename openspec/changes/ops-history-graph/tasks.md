# Tasks

## 1. Data

- [ ] 1.1 `graph(limit)` and `commit(sha)` in `RepoBackend`, `LocalBackend` and the relay (`nvimos.git.graph`, `nvimos.git.commit`)
- [ ] 1.2 `lib/state/history.dart`: lanes, branch attribution, stack parents, with unit tests on fixture output

## 2. View

- [ ] 2.1 the graph list: lanes, labels, subject, author, date, hash; stack bands
- [ ] 2.2 the commit detail: message, author and dates, parents, branch it came on, files with counts
- [ ] 2.3 the diff of a file against the first parent, in the shared diff pane
- [ ] 2.4 keys (pane rules, `y`), Help key table, PLAN.md

## 3. Later (after the user has seen it)

- [ ] 3.1 range split button (7 days, the default, 30 days, 6 months, 1 year, 3 years, full history), kept per repo in `Prefs`; auto-widen on a first visit; pages of 500
- [ ] 3.2 a stacked branch pulls in its commits older than the range, back to its merge base
- [ ] 3.3 a grouped view: one foldable heading per stack, beside the bands
- [ ] 3.4 merge commits: a toggle between everything brought in and what the merge did (`--cc`)
- [ ] 3.5 filters: only this stack, text search, by path
- [ ] 3.6 the divider between the graph and the commit detail is draggable and stays under the pointer without lag: a drag rebuilds neither side; frame cost measured (`history.resizeDetail`) on a long graph with a large diff; tests
- [ ] 3.7 a columns dropdown next to the range one: every column of the graph list with a check mark, a click shows or hides it; the choice is saved in `Prefs` and applies to the timeline and the grouped view; tests
- [ ] 3.8 the row of a merge commit has a slightly different background (flat or a gradient, see Open), as a marker in the list; no icon, bold text or line; in the timeline and the grouped view, also when filtered; selection and hover stay clear; tests
- [x] 3.9 the branch and tag pills are a column of their own, between the lanes and the subject: the same width on every row, empty for a commit without pills, so the subjects line up; in the timeline and the grouped view, where the Labels check mark now counts too; tests
- [x] 3.10 a heading row above the list names the columns, lined up with them at every width, in the timeline and the grouped view; it stays put when the list scrolls; a right click on it opens the same columns menu as the button (one shared widget); tests
- [x] 3.11 a merge whose subject is exactly `Merge branch '<name>'` shows a tiny merge icon and the branch name instead, 2 px smaller than the other subjects, in the timeline and the grouped view; other merge subjects stay as they are; tests
- [x] 3.12 the date column shows the relative time without "ago"; its tooltip has the date and time as `yyyy-mm-dd hh:mm`; tests
- [x] 3.13 every subject has the room of the merge icon (3.11) in front of it, empty without the icon, so the text of all subjects and their heading line up; tests
