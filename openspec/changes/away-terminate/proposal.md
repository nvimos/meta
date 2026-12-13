# away-terminate: stop running away processes, and leave a trace

Status: draft, under review. Task: TASK-317. Code: `nvimos-away-team`.
Builds on `away-run-logs`.

## Why

`make install` replaces `away.exe` while supervisors may be running. Today they are only worked
around by moving the busy file. A killed or interrupted process leaves no record of what it was
doing. Stopping them on every install also exercises the failure paths.

## What I do and see

I run `away terminate`. It asks every running away process (a background `away run`, a `--wait`
run, the tick supervisor) to stop, and prints `signaled: 2`. With nothing running it prints
`signaled: 0`. Afterwards `away logs <id>` ends with a line saying the run was aborted.

## `away terminate`

- Signals every other running away process of this user and state directory, never itself.
- Always prints `signaled: <n>` on standard error and exits 0, also when n is 0.
- Does nothing else: no force kill, no job changes of its own.
- It does not disable the scheduled task, so a later tick can start a new supervisor.

## On a stop signal

On terminate, Ctrl-C, Ctrl-Break, console close, logoff or shutdown, an away process:

1. writes to `away.log` what it was doing (command, job id, pid, phase),
2. kills the run's whole process tree,
3. writes what is buffered of the run log, then a line `aborted: <cause>`, and flushes,
4. releases its locks and exits non-zero.

An aborted run does not fail the job: it stays scheduled and can run again.
A hard kill (`taskkill /F`) cannot be handled; the run log then holds what was flushed.

## Abort count (owner, 2026-12-13)

No new state and no separate listing. The job record counts its aborted runs, and
`away list -v` shows a line when the count is above zero:

    aborted: 2 times, last 2026-12-13 14:05:11 (local), terminate

`list --json` carries the same fields. This adds `aborts`, `last_abort` and `last_abort_cause` to
the frozen `internal/job` (owner-requested contract amendment; only these fields). A hard kill
cannot be counted by the killed process.

## Log flushing (amends away-run-logs)

The run log is written while the run goes, through a 4 KiB buffer, flushed when full, at the end
and on a stop signal. No flush per line.

## `make install`

After building, run the new `./away.exe terminate` up to 4 times, pausing a second between, until
it prints `signaled: 0`. Then copy. If the copy fails, move the old binary to a temp folder and
copy again (done in `8cc8892`). After 4 rounds it carries on; it never force-kills.

## Technical

- Windows cannot send a signal to an unrelated process, and `CTRL_BREAK` only reaches a shared
  console. Proposed: each long-running away process creates a named event
  `Local\away-stop-<state dir hash>-<pid>` and records its pid under `<state dir>/procs/`.
  `terminate` sets the event of each live pid (identity checked, so a reused pid is not counted)
  and removes stale entries. Unix: `SIGTERM`.
- Event, console control and signals all cancel one context, so there is one shutdown path.
- Processes of an older binary have no event and are not counted.
- `away-spec.md` section 3 and help change in the same commit.

## Tests

With fakemake: terminate with nothing running; with a run in progress (count, exit, tree gone, job
still scheduled, log ends `aborted`); two processes; stale pid entry; output before the abort is
in the log.

## Not in this change

Force kill, stopping other users' processes, disabling the scheduled task.

## Review reconciliation (deepseek-v4.1-flash-free, 2026-12-13)

These override the text above where they differ.

- `terminate` never signals itself **or its ancestors**, so `make install` under an away job
  does not kill itself.
- It waits (bounded, 30 s) for the signaled processes to exit, then prints `signaled: <n>`; any
  still alive get one `still running: <pid>` line each.
- The named event is the reliable path. Console events are handled where delivered, blocking
  until shutdown is done; close, logoff and shutdown are not promised for hidden processes.
- The abort cause is carried into the outcome: an aborted run is never marked `failed`, even if
  make died first. `killed_by` gets the value `abort` (spec section 5), `running_since` and
  `run_pid` are cleared, the job stays active.
- Order on stop: flush the run log, kill the tree, write `aborted: <cause>`, flush and sync; the
  whole path has a deadline.
- Registry entries are `procs/<pid>-<creation ticks>`, created at process start; access-denied
  events are skipped. `signaled` counts reachable processes (same session and state dir).
- Spec sections 2, 3, 5, 6 and 9 are updated as needed; `terminate` covers what `away stop` was
  meant for.
- Added tests: install from under a supervisor, slow shutdown, stale entry, older binary.

## OPEN-DISAGREEMENT (owner may rule; does not block)

- Reviewer: do the Job Object tree kill in this change, since `taskkill /T` is slow and misses
  reparented children. Decision: separate work; this change keeps the existing kill.
