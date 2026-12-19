---
id: TASK-263
title: 'ops: History auto-fetch while shown, soft-fail header note'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - ui
  - history
dependencies:
  - TASK-257
  - TASK-260
  - TASK-262
ordinal: 263000
---

## Description

OpenSpec change `ops-remote-branches`, the auto-fetch slice. While History is shown it fetches every
remote once, then every 5 minutes (TASK-257's bounded, quiet fetch), as long as **Fetch remotes
automatically in History** is on (TASK-260, on by default). The graph reloads only when a ref moved.
A failure is a dim note in the header (`fetched 14:02 · m1 unreachable`). The pickers of Pull request
and Changes never fetch on their own.

## Checks

- [ ] `HistoryState.active(bool)`, called by the shell's `_setMode` and for the initial mode; the
      timer runs only while active
- [ ] one fetch at a time; one that ends after History was hidden updates the note, no reload
- [ ] reload only when the fetch reports a moved ref
- [ ] header note: time of the last success, the unreachable remotes, a repo skipped by the
      preflight with the key named
- [ ] an older relay without fetch: auto-fetch off with one note
- [ ] tests on the fake clock: fetch on show and after `pump(5 minutes)`; none while hidden; none
      with the setting off; failure sets the note and throws nothing; older relay notes once

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] push to `origin/main` from elsewhere, open History: the new commit shows without a manual fetch
- [ ] stay 5 minutes in History: it fetches again
- [ ] the Mac asleep: the note names `m1`, `origin` still updates (not tested 2026-12-19: no Mac available now)
- [ ] leave History: no more fetches; setting off: none at all
