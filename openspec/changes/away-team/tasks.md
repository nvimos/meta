# Away Team tasks

Written by: opencode/muse-ember-1.1-free, 2026-12-12

Ordered by the brief's build order (`nvimos-away-team/initial-prompt.md` section 5): spike and
freeze, then foundation, execution/runner, CLI + vertical slice, tick/scheduler/power, and
input+UI gated on the spike. Each task names its acceptance checks; a task is done only when its
checks pass on evidence (builder does not grade: a fresh-context reviewer re-runs them).

## 1. Spike and freeze (W0, gate for everything below)

- [ ] 1.1 Spike: Job Object kills a detached grandchild; tick-process death kills the run
  - Accept: sleeping-child fixture is dead after cap-kill, stop-kill, and supervisor death; no orphan process remains
- [ ] 1.2 Spike: `SetThreadExecutionState(ES_CONTINUOUS|ES_SYSTEM_REQUIRED)` holds off sleep mid-run
  - Accept: machine does not sleep for the run's lifetime with the hold set, and sleeps normally after release
- [ ] 1.3 Spike: one task-XML task (logon + periodic triggers, battery/wake/hidden settings) registers as a standard user
  - Accept: `schtasks` accepts the XML; task properties read back match the XML values
- [ ] 1.4 Spike (UI go/no-go): injected flags for AHK SendInput/SendEvent/SendPlay (keyboard + mouse), hook interaction, injection on a locked desktop
  - Accept: recorded per mode/keyboard-vs-mouse; locked-desktop result is explicit go or no-go for section 6
- [ ] 1.5 Freeze the shared contract after the spike: `internal/job` types (`Job` incl. `blocked` state, `StateChangedAt`, `LastCount *int`, `RunningSince`/`RunPID`/`RunPIDCreated`, `KilledBy`, `LogPath`), `RunOutcome`, and the `Store`/`Clock`/`Battery`/`Idle` interfaces, plus PM-owned `internal/log`, `internal/dur`, `internal/tick`
  - Accept: contract compiles against stub implementations; no lane edits it afterwards without a PM-recorded change

## 2. Foundation (W1)

- [ ] 2.1 `internal/pathutil`: `Normalize`, `Fold`, `ToReport` (forward slashes), `ToWindows`; MSYS `/c/x` -> `C:\x`; UNC passthrough
  - Accept: table tests cover Windows/UNC/MSYS inputs, trailing slashes, case folding for identity with original casing kept for storage/display
- [ ] 2.2 `internal/makefile`: variable discovery via `make -pq` / `make -pn <target>` (never bare `-p`), regex fallback, case-insensitive match rewritten to Makefile spelling, `DRY` stripped in any case, unknown-variable rejection text
  - Accept: tests cover env-only names (`JOBS`), `export`/`override`/`+=`, unknown var rejected with the defined names listed, and no default target is executed during discovery
- [ ] 2.3 `internal/store`: `{schema_version, jobs}` wrapper, last-good `.bak`, quarantine-and-restore on parse failure, atomic temp-rename with 5 x 500 ms retry, OS-level locks (`LockFileEx` class) held only around load -> mutate -> save, job ids (6 hex of SHA-256 over folded dir/target/sorted vars, collision extends by 2, unique-prefix `cancel`)
  - Accept: corrupt-store test quarantines `jobs.json.bad-<ts>`, restores `.bak`, and the CLI still answers; concurrent-add test loses no job; id-collision test extends the id; rejected records capped at the last 100; timestamps stored UTC

## 3. Execution / runner (W2)

- [ ] 3.1 `internal/proc`: spawn the captured `make.exe` with captured environment, make flags stripped (`MAKEFLAGS`/`MFLAGS`/`MAKELEVEL`/`MAKE_TERMOUT`/`MAKE_TERMERR`), Windows Job Object per run, merged stdout+stderr to a capped per-run log (`state\logs\<id>-<ts>.log`, last ~200 KB), `WaitDelay` 2 s, non-UI runs at `BELOW_NORMAL_PRIORITY_CLASS`
  - Accept: detached-grandchild kill test passes; `taskkill /T` fallback fires only as a logged fallback with PID + creation-time verification; run log path lands on the job record
- [ ] 3.2 `internal/probe` + `internal/runner`: one status-line runner for dry and real runs — probe 5m cap with `probe still running after Ns (cap 5m)` markers at 20 s/60 s, real-run cap from `max_run` (default 20m, `0` = no cap), status parse `remaining work = yes|no [count=N]`, kill reasons `cap|battery|activity|cancel|timeout` recorded as `killed_by`
  - Accept: parse branches tested (yes / no / count / absent / garbage); absent status line on a completed real run re-probes once; killed runs never re-probe and are stall-neutral; timeout kills the whole tree
- [ ] 3.3 Probe tripwire: directory mtimes + file count before/after (`.git` included; `Thumbs.db`, `desktop.ini`, OneDrive temp files and the Makefile set excluded), rejection `dry run modified files`
  - Accept: tripwire catch and each false-positive exclusion tested on temp trees (never the user's real folder); documented as a tripwire, not a guarantee

## 4. CLI + vertical slice (W3)

- [ ] 4.1 CLI parsing: subcommand vs implicit `add`; flags before target only (flag-like target/var is usage exit 2); duration parser (`s/m/h/d/w/mo/y`, combined forms, plain integers and zero/negatives rejected except `--max-run 0`); `cancel -i` selection parser (commas/spaces, `N-M` ranges incl. reversed, dedupe+sort, out-of-range cancels nothing), 180 s prompt timeout (exit 3), non-TTY exits immediately
  - Accept: parser table tests cover `1 2 3 4`, `1,2,3,4`, `1-4`, `2,3 10-20 40 50`, reversed `20-10`, `-t 5s` timeout, and every exit-code branch (0/1/2/3/130)
- [ ] 4.2 `add` pipeline in order: folder/Makefile exists -> variables normalized (2.2) -> long-path **warning** (>= 260 UTF-16 units, warn not reject) -> power/sleep warnings printed and logged -> environment captured at add (2.3/3.1) -> probe -> accept as `active` with id printed, or reject persisted with reason; re-`add` of an existing id updates `ui`/`max_run`, keeps state, returns the existing id
  - Accept: each rejection reason is observable in `list` and `away.log`; a remote/removable job path warns loudly at add; Ctrl-C during probe writes no record
- [ ] 4.3 Remaining commands: `list` (grouped by state, `--json`), `status` (task state, last/next run, active count, battery/sleep warnings, wake-to-run), `cancel <id>`/unique prefix, `cancel <dir> <target>`, `cancel -i`, `resume` (stalled/failed -> active, stall reset), `prune --dry-run` (30 days default, terminal states only, age from terminal-state time)
  - Accept: scripted checks against a temp state dir for each command; `prune --dry-run` deletes nothing and `prune` never touches `active`/`stalled`/`blocked`
- [ ] 4.4 Minimal manual `tick-all` (section 5 replaces it) so the slice runs end to end
  - Accept: dummy-Makefile e2e through the built `away.exe` proves probe -> accept -> run -> status line -> `done`, driven the way a user drives it

## 5. Tick / scheduler / power (W4)

- [ ] 5.1 Long-lived `tick-all` supervisor: one instance owns the loop (second instance refuses `already running (pid N)`), pre-flight -> `blocked` on unreachable folder/Makefile/`make` (no stall tick consumed), then sequential runs with start gates (idle, battery, UI lock, sleep re-checked at each job boundary), crash recovery at start (stale `running_since`/`run_pid` marker reaped and logged, job left `active`), cancel of a running job via `state\cancel\<id>.req` polled every <= 10 s
  - Accept: fake-clock/fake-battery tests drive every transition (`active`/`blocked`/`done`/`stalled`/`failed`/`cancelled`); stall counts completed runs only (with and without `count=`), cap-loop counter stalls a job that only hits the cap; `failed` only on nonzero exit or the 3rd consecutive infrastructure error; tick killed mid-run leaves no orphan and no stale marker next tick
- [ ] 5.2 Scheduler (`internal/sched`): `enable` writes the task XML (UTF-16LE, read-merge-write, logon + 15-minute periodic triggers, `DisallowStartIfOnBatteries=false`, `StopIfGoingOnBatteries=false`, `WakeToRun=true`, `Hidden=true`, `ExecutionTimeLimit=PT0S`, `MultipleInstancesPolicy=IgnoreNew`, name `away-tick-<username>`) and registers it with `schtasks /Create /XML`; `disable` disables, never deletes; `status` parses `schtasks /Query /XML` back
  - Accept: XML round-trips through a parser test against captured `schtasks` output; re-`enable` preserves a user's `WakeToRun`; `status` reports task state, last/next run, wake-to-run and active-job count from the task itself
- [ ] 5.3 Power (`internal/power`): pure `AllowStart`/`ShouldStop` decisions — start on battery >= 35% and discharging, stop < 30% on 2 consecutive readings 10 s apart, charging exempt, 255/unknown = no restriction + one warning; Win32 impl via `GetSystemPowerStatus` and registry/API sleep/lid/hibernate reads (no localized `powercfg` text parsing); `SetThreadExecutionState` wake hold for the run's lifetime
  - Accept: decision table tested at 29/30/31/32/35% and 255 (start and stop sides); stop-for-battery leaves the job `active`, not `failed`; sleep/lid warnings appear at `add`, `status`, tick start and each job boundary

## 6. Input + UI jobs (W5, gated on the 1.4 spike)

Not started until the spike says go; if it fails, this section defers to v1.1 and v1 ships CPU jobs
on `GetLastInputInfo` alone (start gate >= 10 min idle, stop by polling during runs).

- [ ] 6.1 `internal/input`: `LockOSThread` thread with its own message loop, `WH_KEYBOARD_LL` + `WH_MOUSE_LL` hooks (callback records real-input timestamps only, ignores injected, stays within the 300 ms budget), unhook-on-timeout watchdog with reinstall, injected decoder (keyboard 0x10/0x02, mouse 0x01/0x02) behind the `Idle` interface with an injectable event source
  - Accept: decoder unit tests pass; activity-run state machine (60 s gap, 5-minute grace) is proven on a fake clock without real hardware — under 5 minutes does not stop a run, over 5 minutes does
- [ ] 6.2 `--ui` jobs: `--ui` flag at `add` only, global `ui.lock` (one UI job at a time), start only with no activity run in progress, own injected input never counts as activity, real input stops a UI job on the shorter UI grace, killed as a process tree like any job
  - Accept: two UI jobs never overlap; a synthetic AHK session neither stops itself nor counts as user activity; a running UI job is stopped by sustained real input and by `cancel`
- [ ] 6.3 Owner-gated live confirmation (built in 6.1/6.2, run only on the owner's explicit go): injected-flag live tests, AHK hook interaction, locked-desktop behaviour, activity grace with real hardware input
  - Accept: each live result recorded in `progress.md` with what was and was not checked; unrun boxes stay open

## 7. Review and gated verification

- [ ] 7.1 Fresh-context review (different model from each builder) of the merged tree per wave; every correction becomes a lasting check in the same change
  - Accept: review re-runs the lasting checks itself; builder sign-off alone never closes a task
- [ ] 7.2 Lasting checks at every merge: `go vet`/`go test ./...` (covering files while iterating, full suite at merge), dummy-Makefile e2e, parser/battery/store/stall tables, task-XML round-trip; tests clean up temp dirs and processes and never write to the real `%LOCALAPPDATA%\away`
  - Accept: suite green with before/after temp-and-process counts recorded; no test touches the user's real state folder
- [ ] 7.3 Owner-gated spec section 12 live runs: probe contract branches, process-tree kill on cap and stop, scheduling enable/disable/status on the real machine, `cancel -i` selections incl. `-t 5s`, crash recovery and corrupt-store recovery
  - Accept: run only when the owner asks in that request; results recorded in `progress.md`, boxes not covered stay open
