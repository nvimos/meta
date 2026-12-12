---
id: TASK-259
title: 'ops: shared branch picker with a section per remote'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - ui
dependencies:
  - TASK-257
ordinal: 259000
---

## Description

OpenSpec change `ops-remote-branches`, the picker slice. One branch list replaces `RevPicker` (a
flat list in a text field) in Pull request base and head and the Changes switcher; History's ticks
come in TASK-262. Local branches first; then a collapsed section per remote. A local row shows its
upstream marks. Changes folds a tracked remote into its local row; Pull request and History list it,
marked "upstream of main". Choosing keeps today's behaviour; the remote policies are TASK-260 and
TASK-261.

## Checks

- [ ] a row model (header, local, remote) in a state class: open sections, filter, cursor; one widget
      with a row builder per use (act / pick / tick), rows built lazily
- [ ] sections: `origin` first, the rest alphabetical; URL in the header tooltip; a header stays when
      its remote has no rows to list
- [ ] Right / Left on a header open and close it (click too); elsewhere they move the caret; pane
      motion only once the picker is closed
- [ ] local rows: `↑n ↓n` or `gone` from TASK-257's track counts
- [ ] fold option: on for Changes, off for Pull request (the tracked remote row marked)
- [ ] typing filters every section, collapsed ones too, and opens those with a match
- [ ] F5: fetch the section's remote (all on a local row); a button fetches all; the list reloads
      after
- [ ] UI rules: pointer cursor, tooltips, `expectTooltipsInSemantics`, `expectStableFocusWhileTyping`
- [ ] keys in the handler, `keyTable` and `PLAN.md`
- [ ] widget tests: open / close, filter opens a match, fold in Changes and not in Pull request,
      the marks

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Changes and Pull request show `origin` and `m1` as collapsed sections; Right opens one
- [ ] Changes: `main` shows its marks and no `origin/main` row; Pull request lists `origin/main`
- [ ] typing a remote branch's name opens its section; F5 on `m1` fetches the Mac
