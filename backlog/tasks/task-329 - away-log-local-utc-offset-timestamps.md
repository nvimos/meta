---
id: TASK-329
title: 'away: away.log timestamps use the local UTC offset'
status: Needs Test
assignee: []
labels:
  - project:away
  - go
created_date: '2026-12-13'
dependencies: []
ordinal: 329000
priority: medium
---

Written by: Muse Ember 1.1 Free (OpenCode), 2026-12-13

## Description

`%LOCALAPPDATA%\away\away.log` timestamps are UTC, so they never match
the wall clock the reader is looking at. `internal/log/log.go` formats
each line with `.UTC().Format("2006-01-02T15:04:05.000Z")` — at 14:05
local in Norway (UTC+1) the log says `2026-12-13T13:05:11.123Z`, and
every reader converts by hand.

Change the log timestamp to local wall-clock time in a fixed-offset
zone equal to the UTC offset of the machine's local time at the moment
the line is written:

    2026-12-13T14:05:11.123+01:00 tick_start ...

- Offset only, no zone name (`+01:00`, not `CET`): unambiguous, still a
  single whitespace-free token, and sortable as text within one offset.
- DST-aware and evaluated per line: `+02:00` in summer, `+01:00` in
  winter, and a DST change mid-file changes the suffix from that line
  on. The repeated hour at fall-back stays unambiguous via the offset.
- Non-hour offsets preserved exactly (`+05:30`, `+05:45`, `-03:30`) —
  the offset is the local one, not rounded to the nearest hour.
- Millisecond precision and the rest of the line format are unchanged;
  the instant represented is the same, only its rendering changes.

## Scope

- `internal/log/log.go`: the writer (`Logger.Log`). Note
  `internal/cli/clock.go`'s `nowUTC` seam is for store timestamps, not
  the logger — despite its comment.
- `internal/log/parse.go`: `runLineTime` currently accepts only the
  literal `...Z` layout. It must also accept the new offset layout, so
  retained rotations and files that straddle the upgrade (old `Z`
  lines above, new offset lines below) parse; `away list -v` run
  durations come out identical.
- `away-spec.md` §10 (rotated logging in `away.log`) updated in the
  same commit.
- Out of scope: `jobs.json` storage stays UTC (D14 — local time is for
  display/log reading only), and per-run log filenames under
  `<state dir>/logs/<job id>/` keep their UTC stamps unless the owner
  asks separately.

## Verify

- [ ] Writer test: with `Logger.Now` injected in a non-UTC zone, lines
      carry that zone's offset and wall-clock time (not `Z`); two
      injected times either side of an offset change get different
      suffixes.
- [ ] Parser test: a mixed file — legacy `Z` run_start/run_end pair
      plus offset-format pair, including across a rotated sibling —
      yields the same runs and durations as before.
- [ ] Live check: run any away command against a temp `LOCALAPPDATA`;
      `%LOCALAPPDATA%\away\away.log` lines match the local clock and
      carry the local offset; `away list -v` still computes durations
      from a log containing pre-change `Z` lines.

## Done (2026-12-13)

Merged as `e074556` (`PR-awaylog-offset`; builder muse-ember, review
subq-savant VERDICT merge with both minors fixed, verifier iceman PASS
4/4); installed `v1.0.0-dev-ge074556`. New `away.log` lines render in
`time.Local` with the UTC offset (e.g. `+01:00`); the parser accepts
legacy `Z` lines so retained rotations and `list -v` durations are
unchanged.
