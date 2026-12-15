---
id: TASK-330
title: 'away: list the available run logs (list --logs, logs -l)'
status: Needs Test
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-13'
dependencies: [TASK-316]
ordinal: 330000
priority: high
---

Written by: Muse Ember 1.1 Free (OpenCode), 2026-12-13

## Description

Run logs are kept per job under `<state dir>/logs/<job id>/` (up to 6942
files), but there is no way to see which ones exist: `away logs <id>`
streams only the newest, and everything older is invisible short of
browsing the filesystem. Add listing to both commands that already deal
in jobs/logs:

- `away logs -l [<id>]` (`--list` long form too)
- `away list --logs`

Both list the available run-log files, newest first, one per line as
`<filename>  <bytes>` (the filename carries the UTC start stamp, e.g.
`20261213T114808.455Z.log`).

Selecting one log to read uses a negative offset from the newest:
`away logs <id> -1` is the log before the latest, `-2` the one before
that, and `0` (or no index) the latest. An offset past the oldest log
clamps to the oldest log instead of erroring. After the log body goes
to stdout, the effective index actually used is printed to stderr as
`away logs: showing -<k>` (`away logs: showing 0` for the latest)
whenever an index was given explicitly — e.g. `-200` against 10 logs
shows the oldest and reports `away logs: showing -9` on stderr after
the log output. Selection is by recency order (the listing's order),
not by the stored `last_run_log` pointer: index 0 is the newest file
by name order.

The same listing code serves both forms
(a `runlogs.List`-style API reusing the traversal and name ordering
`runlogs.Prune` already has: only regular files matching the log name
pattern, one level under `logs/<job id>/`, collision suffixes ordered
numerically so `-10` is newer than `-2`).

Pinned behaviour:

- `logs -l <id>` with files: exit 0, newest-first lines for that job.
- `logs <id> -N`: streams the selected log (see above), clamps at the
  oldest, and prints the effective index to stderr after the log output
  only when an index was given. An index combined with `-l` is a usage
  error (the listing already shows every file).
- `logs -l <id>` for a known job with no files: says so, exit 0 (mirrors
  `no run log recorded for <id>`).
- `logs -l <id>` for an unknown id: error, exit 1 (mirrors `logs <id>`).
- `logs -l` and `list --logs` with no restriction: every job directory
  under `logs/` (including removed jobs' retained logs, as with
  `logs --prune`), grouped under a `<job id>` header line, job ids
  sorted; no logs at all: says so, exit 0.
- `list --logs .`: only jobs in the current folder (store jobs, via the
  existing `jobsInDir` filter); a state positional (`list --logs failed`)
  likewise restricts to store jobs in that state. Orphan directories are
  excluded whenever `.` or a state filter is given.
- Mutually exclusive combos are usage errors (exit 2): `logs -l` with
  `--prune`/`--keep`; `list --logs` with `--json` or `-v` (text listing
  only in this task).

Out of scope: positive/absolute log numbering (selection is offsets
from the newest only), `--json` output for the listing, and any change
to retention.

## Verify

- [ ] `logs -l <id>` lists a job's fabricated files newest-first,
      including a same-millisecond `-2`/`-10` collision pair in the
      right order, with byte sizes; foreign files (e.g. `notes.txt`)
      and loose files directly under `logs/` are ignored.
- [ ] `logs -l` (no id) groups multiple jobs plus an orphan directory
      that has no store job; `list --logs` prints the same listing.
- [ ] `list --logs .` and `list --logs <state>` restrict to the matching
      store jobs and drop the orphan directory.
- [ ] Exit codes: known job without logs 0 with a message; unknown id 1;
      `-l`+`--prune`, `--logs`+`--json`, `--logs`+`-v` all 2.
- [ ] Selection: with 10 fabricated logs, no index and `-0` show the
      newest, `-1`/`-2` the next older two, `-200` the oldest with
      `away logs: showing -9` on stderr *after* the stdout log body
      (streams captured separately); index + `-l` exits 2.
- [ ] Spec section 3 (run-logs paragraph + `logs`/`list` descriptions),
      stacked help (`logs` detailed help, state-section list line), and
      shell-completion flag tables updated in the same commit; tests in
      `internal/runlogs` and `internal/cli` (temp state dirs only).

## Change

No openspec proposal: independent follow-up to `away-run-logs`
(TASK-316, merged), found while prioritizing log work after TASK-329.

## Done (2026-12-13)

Merged as `bed69a5` (`PR-logs-list`; builder muse-ember, review
subq-savant VERDICT merge with minors fixed, verifier iceman PASS 6/6);
installed `v1.0.0-dev-gbed69a5`. `away logs -l [<id>]`, `away list
--logs` (with `.`/state restriction) and `away logs <id> -N` selection
(clamp to oldest, effective index on stderr after the body) are live;
PM seat smoke on fabricated temp state passed.
