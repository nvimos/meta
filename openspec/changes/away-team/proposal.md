# Away Team: a probe-admitted, stall-guarded Windows job queue

Tags: away, go, windows, cli, agents, jobs
Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).
Written by: opencode/muse-ember-1.1-free, 2026-12-12

## Why

Long Makefile jobs (webp conversion, batch asset work) need the machine to sit idle for hours, and no
scheduler understands "run this only while I am away, stop when I come back, and don't spin forever on
a target that stopped making progress". `at`/`batch` cannot probe whether there is work left, cannot
stop on real input, and do not know about battery or sleep.

**Away Team** (`away.exe`, Go, Windows 11) is a job queue in the spirit of `at`/`batch` with two
additions: admission by probe and a stall guard. It never knows what a job does; it knows only the
probe contract and the run contract.

The binding specification is `nvimos-away-team/away-spec.md` as amended to the decided v2 contract
below; the implementation brief is `nvimos-away-team/initial-prompt.md`. This change records the
decided design and the build order. Where an earlier draft of this proposal or the brief disagreed
with the v2 contract, the v2 contract below wins.

## What changes

- New Go CLI `away.exe`: `add` (also the bare `away <target> [VAR=value ...]` form), `list`, `status`,
  `enable`, `disable`, `cancel`, `resume`, `prune`, `tick-all`.
- Admission by probe: `make <target> <vars> DRY=1` (5-minute cap, progress markers at 20 s/60 s) must
  print a status line; `remaining work=no`, a nonzero exit, a timeout, a missing status line, or a
  probe that modified files (tripwire) rejects the job with a reason.
- **Status line on every run, with an optional count:** dry runs and real runs end with
  `remaining work = yes|no [count=N]`. away parses it from the run's own output when present; after a
  *completed* run without one it re-probes once. Killed runs never re-probe. The optional count gives
  the stall guard its source: with `count=`, stall is 3 consecutive completed runs whose count did not
  decrease; without it, stall is 3 consecutive completed runs ending `yes`. Killed runs (cap, battery,
  activity, cancel) are stall-neutral — a cap-kill is expected, not evidence of a stall (a separate
  consecutive-timeouts counter stops a job that only ever hits the cap).
- **Long-lived tick-all supervisor:** `tick-all` is a long-lived supervisor for the session, not a
  one-shot pass. It owns the activity/idle checks and any input hooks for its whole lifetime, iterates
  jobs as they become runnable, and exits cleanly on its stop conditions. A second concurrent
  instance refuses with `already running (pid N)`. Because the supervisor lives across ticks, real
  input between jobs is observed, not lost in a between-ticks gap.
- **Task XML scheduling:** `away enable` writes one scheduled task as XML and registers it with
  `schtasks /Create /XML` (one task, logon + 15-minute periodic triggers). `schtasks /Create` alone
  makes only one trigger. Explicit settings: `<DisallowStartIfOnBatteries>false`,
  `<StopIfGoingOnBatteries>false`, `<WakeToRun>true`, `<Hidden>true`, `<ExecutionTimeLimit>PT0S`,
  `<MultipleInstancesPolicy>IgnoreNew</MultipleInstancesPolicy>`, name `away-tick-<username>`.
  `status` reads the task's own XML back. Re-enabling merges into the existing XML — never a blind
  `/F`, which would clobber the user's `WakeToRun`; the XML is written UTF-16LE.
- **Job Object kill:** each run is placed in a Windows Job Object
  (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, `TerminateJobObject`), so cap/battery/activity/cancel kills
  take the whole process tree with them and tick-process death leaves no orphans and no stale run
  locks. `taskkill /T` is a logged fallback only, verified by PID + creation time. "We killed it" is
  away's own bookkeeping (`killed_by`), never inferred from the child's exit code.
- **Battery 35/30 hysteresis:** start on battery at >= 35% *and discharging*; stop at < 30% on 2
  consecutive readings 10 s apart; charging exempts the percent rules; a reading of 255/unknown means
  no restriction plus one warning. On AC there is no restriction. This replaces the spec's 30/31 pair,
  which churns start -> kill at the boundary. During runs away holds the machine awake with
  `SetThreadExecutionState(ES_CONTINUOUS|ES_SYSTEM_REQUIRED)` (no display required).
- **Blocked state:** pre-flight at tick (folder, Makefile or resolved `make.exe` unreachable — e.g. a
  network/removable drive is away) makes the job `blocked`: deferred and retried next tick, consuming
  no stall tick, not `failed`. At `add`, a remote/removable path in the job folder gets a loud warning.
- **Environment capture at add:** the resolved absolute `make.exe` path and the session `PATH`
  (sidecar under `state\env\`, shared across jobs, converted to native form) are captured at `add`
  and replayed at run time, so a later shell cannot change which make runs or break recipes. On every
  spawn, `MAKEFLAGS`, `MFLAGS`, `MAKELEVEL`, `MAKE_TERMOUT` and `MAKE_TERMERR` are stripped (an
  inherited `-n` would silently make real runs no-ops).
- **Long paths warn, do not reject:** if the normalized folder or known output paths would exceed
  260 characters (counted in UTF-16 units) without long paths enabled, `add`/`status` warn and let a
  real make failure surface — Makefile output paths are unknowable in advance. (Spec amendment.)
- **Store:** `%LOCALAPPDATA%\away\jobs.json` in a `{schema_version, jobs}` wrapper with a last-good
  `.bak`; a parse failure quarantines the bad file (`jobs.json.bad-<ts>`), restores `.bak` and logs
  loudly instead of bricking every command. Atomic temp-rename with 5 x 500 ms retry; timestamps UTC
  in storage, local in display; per-run capped output logs; `away.log` size-rotated.
- **UI jobs spike-gated to v1.1:** v1 core (CPU/make jobs) ships without low-level input hooks; the
  start gate is `GetLastInputInfo` (>= 10 min idle) and the stop check polls it during runs. `--ui`
  jobs and the `WH_KEYBOARD_LL`/`WH_MOUSE_LL` tracker are started only if the W0 spike proves
  injected-flag behaviour, hook interaction with AutoHotkey, and injection on a locked desktop. If
  the spike fails, UI jobs defer to v1.1. One UI job at a time behind `ui.lock`; UI grace is shorter
  than the 5-minute CPU grace (stop on first sustained real input).

## Decided

Decisions closed 2026-12-12. Sources are the spec reviews
(`away-spec.gemini-3-flash-preview#google`, `away-spec.mistral`,
`away-spec.deepseek-v4.1-flash-free#opencode`) and the brief reviews
(`initial-prompts.muse-ember-1.1-free`, `initial-prompts.gemini-flash-latest`,
`initial-prompt.gemini-3-flash-preview#google`, `initial-prompts.deepseek-v4.1-flash-free`,
plus the `*.claude-sonnet-5-5#anthropic.2026-12-12_1056` record reviews), recorded in
`nvimos-away-team/progress.md` and `initial-prompt.md` section 2.

| # | Decision | Source |
|---|---|---|
| 1 | Make environment: **Git Bash (Git for Windows) GNU make on PATH**; resolved `make.exe` invoked directly, no shell wrapper; recipes POSIX-shell; WSL out of scope | all spec reviews |
| 2 | Status line on every run with optional `count=N`; completed run without one re-probes once; killed runs stall-neutral and never re-probe; stall = 3 completed runs (count not decreased, or `yes` when no count) | DeepSeek spec review (blocker: `last_count` had no source); Muse brief review |
| 3 | Long-lived tick-all supervisor for the session; second instance refuses `already running (pid N)`; away re-evaluates idle/activity itself, hooks (when they land) live in the supervisor | DeepSeek spec/brief reviews; Muse brief review ("activity has no owner" between ticks) |
| 4 | Kill primitive is a Windows **Job Object** per run; `taskkill /T` logged fallback only, PID + creation-time verified; `killed_by` is away's bookkeeping | DeepSeek + Muse reviews |
| 5 | **Environment captured at add** (resolved `make.exe`, native `PATH` sidecar), stripped of make flags at every spawn; unreachable folder/Makefile/`make` at tick => **`blocked`**, deferred with no stall tick (spec amendment) | DeepSeek + Muse reviews |
| 6 | **Task XML scheduling**: logon + 15-minute periodic triggers in one XML task, battery flags off, `WakeToRun`, `PT0S`, `IgnoreNew`, per-user name; read-merge-write, never blind `/F` | DeepSeek + Muse reviews |
| 7 | **Battery 35/30 hysteresis**: start >= 35% discharging, stop < 30% on 2 readings 10 s apart, charging exempt, 255 = no restriction + warning (spec amendment replacing 30/31) | Muse brief review (start->kill churn) + DeepSeek (reading noise) |
| 8 | Stay awake during runs via `SetThreadExecutionState(ES_SYSTEM_REQUIRED)`; sleep/lid/hibernate warnings from registry/API reads, never localized `powercfg` text parsing | DeepSeek + Muse reviews |
| 9 | `mo` = 30 days fixed; `0`/negatives rejected for `--older-than`/`--max-run`; `--max-run 0` means no cap and is documented; no fractions | all reviews |
| 10 | Activity-run gap 60 s (named constant); 5-minute grace before a running CPU job stops on real input | all reviews |
| 11 | Injected flags: keyboard `LLKHF_INJECTED` 0x10 or `LLKHF_LOWER_IL_INJECTED` 0x02; mouse `LLMHF_INJECTED` 0x01 or `LLMHF_LOWER_IL_INJECTED` 0x02; decoder unit-tested, live behaviour by spike | Gemini + Mistral + DeepSeek spec reviews |
| 12 | Probe modification check included as a **tripwire**: directory mtimes + file count before/after, `.git` included, OS/sync artefacts and the Makefile set excluded; out-of-tree writes documented as invisible | Mistral + DeepSeek + Muse reviews, over Gemini's full walk |
| 13 | `--max-run` included as an `add` flag (flags before target only), default 20m | all reviews |
| 14 | Prune: 30 days default, terminal states only, age from entering the terminal state, `--dry-run` preview | Mistral + Muse reviews |
| 15 | Long paths: **warn, do not reject** (spec amendment) | Mistral + DeepSeek + Muse reviews |
| 16 | One run at a time in v1 (no intra-tick concurrency); `ui.lock` serializes UI jobs across sessions | DeepSeek + Muse brief reviews |
| 17 | Makefile variable discovery via `make -pq` / `make -pn <target>` only, inside the probe tripwire — never bare `make -p`, which runs the default target; regex scan is fallback; the separate `make -n` admission step is dropped (not side-effect free, keyed on localized text) (spec amendment) | DeepSeek + Mistral/Gemini brief reviews; Sonnet record review |
| 18 | Store hardening and crash recovery: schema wrapper + `.bak` + quarantine-restore, short `jobs.lock` sections (never across a run or probe), `running_since`/`run_pid`/creation-time markers reaped at tick start, `LockFileEx`-class OS locks with one stale rule (owner PID + creation) | Muse brief review + DeepSeek/Mistral reviews |
| 19 | **UI jobs and input hooks spike-gated** (W0: injected flags, AHK hook interaction, locked-desktop injection) and deferred to v1.1 if the spike fails; v1 CPU core uses `GetLastInputInfo` only | Muse + DeepSeek reviews; owner answer recorded in `progress.md` |
| 20 | Exit codes 0 ok / 1 rejected-or-failed / 2 usage / 3 timeout / 130 Ctrl-C; path strategy: Windows paths in state, case-folded identity, forward slashes in terminal reports, one `internal/pathutil` owner | DeepSeek brief review; brief section 2.4 |

## The build split

Ordered by the brief's build order (`initial-prompt.md` section 5): W0 spike and contract freeze,
then foundation -> execution/runner -> CLI + vertical slice -> tick/scheduler/power -> input/UI
(gated on the spike). Five lanes behind a frozen shared contract (`internal/job` plus `Store`,
`Clock`, `Battery`, `Idle` interfaces, frozen by the PM after W0), one worktree and branch per lane,
merged by the PM one at a time; a fresh-context reviewer on a different model grades each merged
wave (builder does not grade). The task list with acceptance checks is `tasks.md` in this change;
claims and handoffs live in `nvimos-away-team/agent-swarm.md`.

## Impact

- New repository `nvimos-away-team`: Go module, `cmd/away`,
  `internal/{job,pathutil,makefile,store,proc,probe,runner,cli,sched,power,input,log,dur,tick}`.
- No change to Ops, relay or the nvim config.
- This planning repo: this change and the backlog task named in `Status` above.

## References

- Specification: `nvimos-away-team/away-spec.md`; brief: `nvimos-away-team/initial-prompt.md`;
  decision/progress record: `nvimos-away-team/progress.md`; board: `nvimos-away-team/agent-swarm.md`.
- Spec reviews (dated, in `nvimos-away-team/.archive/`): `away-spec.gemini-3-flash-preview#google.2026-12-12_1026.md`,
  `away-spec.mistral.2026-12-12_0945.md`, `away-spec.deepseek-v4.1-flash-free#opencode.2026-12-12_1032.md`.
- Brief reviews (dated, in `.archive/`): `initial-prompts.muse-ember-1.1-free.2026-12-12_1047.md`,
  `initial-prompts.gemini-flash-latest.2026-12-12_1048.md`,
  `initial-prompt.gemini-3-flash-preview#google.2026-12-12_1049.md`,
  `initial-prompts.deepseek-v4.1-flash-free.2026-12-12_1051.md`, and the
  `*.claude-sonnet-5-5#anthropic.2026-12-12_1056.md` record reviews.
- Working rules adapted from `nvimos-ops/doc-wip/readme.2026-11-19.agent-collaboration.md` and
  `nvimos-meta/openspec/changes/verify-agent-work/proposal.md` (done means proven; builder does not
  grade; every correction becomes a check).
