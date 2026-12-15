# away-terminate: stop running away processes, and leave a trace

Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).
all three OPEN-DISAGREEMENT items ruled by the OP on 2026-12-14, see
"OP rulings" below — ready to implement). Review archive:
`.prompts/2026-12-13-2102-review-muse-terminate-proposal.md` in the code repo.
Task: TASK-317. Code: `nvimos-away-team`.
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

`away stop <id>` is the per-job counterpart (owner, 2026-12-13): it needs
a job id, signals only the away process running that job (the supervisor
while it runs that job, or that job's background/`--wait` run), and
nothing else. `stop` without an id is a usage error. `terminate` never
takes an id and always signals everything. At implementation, spec
section 3's bare `away stop` line becomes `away stop <id>` in the same
commit.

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
- Owner decision (2026-12-13), overriding the bullet above: `away stop`
  stays a distinct command taking a job `<id>` and signals only that
  job's process; `terminate` signals everything. One of the five owner
  questions from the 2026-12-13 review is thereby settled; the other
  four (install disable window, console promise, abort-count scope,
  tree-kill/exit-code) remain open.
- Added tests: install from under a supervisor, slow shutdown, stale entry, older binary.

## Review reconciliation (muse-ember, 2026-12-13)

These override the text above (and the deepseek reconciliation where they
differ). Points depending on an owner ruling stay under OPEN-DISAGREEMENT.

- Console promise narrowed (already decided in the deepseek reconciliation,
  now pinned against implementation): the named event is the reliable path;
  console Ctrl-C/Break are handled where delivered (foreground/console
  processes only); console close, logoff and shutdown are **not** promised
  for hidden/detached supervisors. Spec section 6.2 gets the narrowed text
  at implementation, ending the main-text contradiction. Windows event and
  console-handler APIs are not in stdlib `syscall` (verified via `go doc`):
  use LazyDLL calls as in `internal/store/lock_windows.go`. Graceful steps
  run under one shutdown deadline (value: 33 s, OP ruling 2026-12-14); the
  abort path kills via the Job Object first and does not wait out the
  10 s `taskkill` fallback.
- Abort-cause seam on every long-running path: `tick.RunOne` (the `--wait`
  and background-run path) gets the same stop watcher the supervisor has.
  The signal context carries its cause (`context.WithCancelCause`);
  `relabelKilledBy` suppresses battery/activity relabelling only for a
  generic parent cancel, never for an abort cause.
- "Aborted never fails", pinned in outcome translation: a run aborted with
  a cause stays `active` with `killed_by=abort` even if make died first or
  the tree kill is unconfirmed. `ErrKillFailed` on the abort path does not
  count as an infra error and cannot stall/fail the job. Only
  `running_since` clearing is real work (`run_pid` is always written 0).
- Log placement: the run log body gets a plain `aborted: <cause>` line
  before `--- end ---`, and the footer JSON (still the last line, so
  `away logs` footer detection is unchanged) gains `"aborted":"<cause>"`
  (omitted otherwise). `away.log` gets a `run_aborted` event with safe
  `k=v` only (`id`, `cause`, `pid` — no free command text).
- Flush-before-kill staging: the runner's kill watcher gains a pre-kill
  flush hook; on abort it flushes the 4 KiB run-log buffer (owned by
  `runOne`, passed in) before killing the tree, then the footer is
  written. Adopting the 4 KiB buffer is stated as a change from today:
  a hard kill can now lose ~4 KiB (previously ~0).
- Registry, pinned: state-dir hash is sha256 of
  `lower(filepath.Abs(filepath.Clean(stateDir)))`, first 16 hex chars.
  Registration at the start of the long-running commands only
  (`tick-all`, `run`, `run --wait`), before the tick lock: create the
  named event first, then write `procs/<pid>-<creation ticks>` (JSON:
  pid, event name, command, start time). Stale entries (pid gone, or
  pid reused with a different creation time) are removed uncounted;
  alive-but-unreachable entries (other session) stay and are not counted
  in `signaled` (reachable processes only, per deepseek reconciliation).
- Ancestor exclusion mechanism: Toolhelp32 parent walk via LazyDLL
  comparing pid + creation time at each level, so `make install` run
  from under a supervisor (supervisor→make→sh→away) does not signal
  itself. The install-from-under-a-supervisor test must also verify the
  Git-Bash sh reparenting behaviour it assumes.
- Frozen-contract amendment procedure: the PM records an interface-change
  D-entry in `progress.md` before the fields land. Fields: `aborts int`,
  `last_abort *time.Time \`json:"last_abort,omitempty"\``,
  `last_abort_cause string \`json:"last_abort_cause,omitempty"\`` — schema
  stays 1 (additive; an older binary's save drops them, stated in the
  spec update). Writers that must merge all three: `persistOutcome`'s
  explicit field list, the `applyOutcome` snapshot, and the revive/cancel
  resets in `add.go`/`cancel.go`.
- `make install` loop mechanics: capture `terminate` stderr to a temp
  file (not a pipe under `pipefail`) and match the exact `signaled: 0`
  line; the 30 s still-running path gets a clock seam for tests. Tests
  run under the standing rules (temp `LOCALAPPDATA`, `slow` tag).
- Spec updates at implementation: sections 2, 3, 5, 6, 9, 10, 12 (item 5)
  and 14, plus the command lists that mention bare `away stop`
  (section 2 summary, section 10, section 14 build order).

## OP rulings (2026-12-14, D56; audible-wizard round)

All three OPEN-DISAGREEMENT items are ruled; nothing below is open.

- Install respawn window — **disable+re-enable**: `make install`
  briefly disables and re-enables the scheduled task so no 15-min/logon
  trigger can start an old-binary supervisor between terminate rounds.
- Abort-count scope — **deliberate only + per-cause counters**:
  `aborts` counts only deliberate stops (terminate, Ctrl-C); battery,
  activity and cap stops are routine suspensions, never aborts, and each
  gets its own per-cause job counter (additive job fields, names at
  implementation; job schema may grow). Precedence and revive defaults
  stand: a terminal cancelled state wins and does not count; revive on
  re-add resets the counters. Definitions section below.
- Tree kill — **in this change**: the Job Object tree kill lands with
  terminate; `taskkill /T` stays only as the fallback (it is slow and
  misses reparented children).
- Abort exit codes — **130/143 split** (PM pick, delegated by the OP,
  grounded in the 128+n shell convention): console Ctrl-C keeps 130
  (128+SIGINT — "someone hit Ctrl-C"); the `away terminate`
  named-event path, including an idle supervisor signalled with no job
  running, exits 143 (128+SIGTERM — the external polite-stop code, as
  used by kill/systemctl/docker/devolutions/camel). Spec §3 exit codes
  become 0/1/2/3/130/143.
- Shutdown deadline — **33 seconds** for the graceful steps before the
  tree kill.

## Definitions (OP, 2026-12-14)

- **Abort** — a stop the PC signalled deliberately: `away terminate`,
  `away stop <id>`, Ctrl-C/Ctrl-Break in the console. Counts on the
  job's `aborts` field, with `last_abort`/`last_abort_cause`.
- **Routine suspension** — a stop by a rule: battery, input-idle
  activity, the per-run cap. Never an abort: recorded per-run as
  `killed_by` in the run footer, and counted per-cause on the job by
  the new per-cause counters (battery stops, activity stops, cap
  kills). The per-cause counters exist so the job can show how often
  each rule stopped it without calling those stops aborts.
