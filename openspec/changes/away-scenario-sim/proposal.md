# away-scenario-sim: in-process scenario tests for add → tick → change

Status: Approved, 2026-12-15 (Project Director). Milestone: release26 (m-0).
Tasks: TASK-357..TASK-361. Code: `nvimos-away-team`. Not started.

## Why

Tick logic and each command have unit tests, but no test follows a job
through several commands and ticks. Bugs live in the interaction: a plain
job starved by a --ui job (TASK-354) was only found by hand. The real Task
Scheduler stays out: too slow, and it is not the business logic.

## What changes

- A scenario harness in a test-only package: one temp store, cli commands
  called in-process, `tick.Run` per `tick` step, a scripted fake make per
  target (a list of outputs and exit codes, one per call), a fake clock and
  fake idle/power. No processes, no sleeps, no Task Scheduler.
- Scenarios are plain Go: a list of steps (`add`, `tick`, `cancel`, `resume`,
  `remove`, `readd`, `setIdle`, `setPower`) and `expect` checks (state,
  count, runs per target, log events).
- Each scenario under 1 s; the set stays in the default suite.

## First scenarios

1. Progress to done (52 → 51 → 0).
2. Stall after three identical outputs.
3. Checker fallback (main target silent, checker answers).
4. Re-add with new vars / checker between ticks.
5. Cancel, then resume.
6. Remove between ticks.
7. --ui and plain jobs side by side across ticks (fairness).
8. Idle or power gate closing mid-tick.
9. Run dies mid-recipe; stale "running" detected, job failed (TASK-364).
10. Task action names a missing exe (seen 2026-12-15: removed
    `away-tick-hidden.exe`); no ticks run (TASK-366).
11. Tick trigger misconfigured: disabled, wrong interval, wrong args or
    user (TASK-367).
12. Drift between away binary, registered task and job store (TASK-368).

## Drift (Project Director, 2026-12-15)

The system holds several artifacts that can fall out of step: the
installed `away.exe`, the registered task (action path, args, triggers),
the job store and run logs (written by older versions), and lock files.
An upgrade can leave any of them behind. Away should run rudimentary
checks and show a warning in `away list` / `away info` when they disagree:
for example the task runs another or a missing binary, the store was
written by a newer schema, or the last ticks came from an older version.
No concrete list yet; the sim models the artifacts so cases can be added
as they are found.

### Implemented checks (TASK-368, 2026-12-16)

- Registered task action exe differs from this away binary (injected
  Scheduler in scenarios; fast schtasks XML probe in production, never
  PowerShell).
- Last tick version in `away.log` differs from this build (including an
  older build that records no version).
- `jobs.json` `schema_version` is newer than this binary supports.
- Leftover `.lock.pid` holder sidecars and `.claim` single-flight files
  whose recorded pid is dead (a clean release leaves `.lock` files behind
  by design, so those alone are not flagged).

Each drift prints one `warning: ...` line in `away list` (text/table, not
`--json`) and `away info`; none when all agree. Scenario 12 builds each
case in `internal/scenario/drift_test.go`.

## Out of scope

- Real make, real Task Scheduler, real hooks (slow tag or probes).
