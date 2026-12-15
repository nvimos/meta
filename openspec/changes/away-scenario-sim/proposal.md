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

## Out of scope

- Real make, real Task Scheduler, real hooks (slow tag or probes).
