# away-run-logs: keep the output of every run

Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).
Code: `nvimos-away-team`.

## Why

`away logs <id>` always answers `no run log recorded`. The runner captures make's combined output
(`internal/runner/capture.go`, last 64 KiB) to read the `remaining work` line, then drops it.
Nothing sets the job field `last_run_log`. When a job fails in the background (`make exited 2`
after 164 ms) there is no way to see why.

## What I do and see

I see `failed` in `away list`, type `away logs 98abb4`, and read what make printed, where it ran
and with which `PATH`. The project's Makefile needs no logging of its own.

## Behaviour

Every run of a job (`away run`, `--wait`, scheduled ticks) writes one file. Commands that are not
jobs are not collected.

- Path: `<state dir>/logs/<job id>/<UTC start, 20261213T114808.455Z>.log`, created exclusively,
  with a `-2` suffix on collision. `last_run_log` stores it relative to the state dir.
- The header is written and closed before make starts; only then is `last_run_log` set.
- Body: make's combined output, raw bytes, written while the run goes through a 4 KiB buffer.
  Up to 8 MiB per file, then a `cut` line; the last 64 KiB follows it, so the end of a noisy
  run is never lost.
- Footer: written after the outcome is decided (so battery and idle stops show their real cause):
  end, duration, exit code, killed_by, remaining, error, bytes cut. A run that could not start
  records the error.
- A logging error never fails or stops the run and never touches `last_error`; it is noted in
  `away.log`, and `--wait` prints one warning.

Format, frozen by a golden test (header and footer are one JSON object each, so make variables
containing newlines cannot forge a line):

    # away run log v1
    # {"job":…,"target":…,"vars":…,"dir":…,"argv":[…],"start":…,"pid":…,"away":…,"path":…}
    --- output ---
    <raw bytes>
    --- end ---
    # {"end":…,"duration_ms":…,"exit":…,"killed_by":…,"remaining":…,"error":…,"bytes_cut":…}

`path` is the parent `PATH`; no other environment variable is recorded.

## `away logs <id>`

Streams the file in `last_run_log`. A file without a footer gets a closing note: the run is in
progress, or its supervisor died. No log yet, or a pruned one: says so, exit 0. Another read
error, or a path outside `<state>/logs`: stderr, exit 1.

## Retention

- Each job keeps at most 6942 files. After creating one, the oldest by name are deleted, never
  the file just created.
- `away logs --prune --keep N` keeps the N newest files of every job, including removed jobs,
  and prints one line per job that lost files. `--keep 0` deletes all.
- `--prune` without `--keep`, `--keep` without `--prune`, N not matching `^[0-9]+$` or
  overflowing, or an id with `--prune`: exit 2, nothing touched.
- Only regular files matching the name pattern, one level under `logs/`; links and junctions are
  skipped; a file already gone is ignored. Pruning a running job's log is allowed: that run's
  log is lost, the run is not affected.

## Technical

- `internal/job` is frozen and already has `LastRunLog`; no change there.
- One writer, in `tick.runOne` (the single production path for `run` and ticks); the runner gets
  an output sink. The log dir comes from the store's state dir, not `%LOCALAPPDATA%`.
- `list -v` "runs in logs" keeps counting `away.log`; its label becomes `runs in away.log`.
- `away-spec.md` section 3, the help for `logs` and completion flags change in the same commit.

## Tests

With fakemake and a temp state dir: a failing run shows in `away logs`; a tick run logs; over the
size limit is marked cut and keeps the tail; bogus make leaves the error; battery stop shows
`battery` in the footer; missing footer is reported; injected cap and clock (collision, oldest
removed); `--prune` per job, other files left, every usage error creates and deletes nothing.

## Not in this change

Non-job commands, live following, viewing older runs from the command line.

## OPEN-DISAGREEMENT (owner may rule; does not block)

- Cap. Reviewer: 6942 files that no command can read are wasted; use 20–50 or add
  `logs <id> --list`. Decision: the owner asked for 6942; the files are readable on disk.
  Worst case about 48 GiB per job at 8 MiB each, though real runs are a few KiB.
