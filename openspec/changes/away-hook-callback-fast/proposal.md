# away-hook-callback-fast (TASK-362)

Status: Approved, 2026-12-15 (Project Director). Not built. Milestone: release26.

## Why

While a `--ui` job runs, away installs low-level keyboard and mouse hooks
(TASK-353). Windows makes every input event wait for the hook callback. A Go
callback can be delayed by the scheduler or GC, which lags keys; past the
LowLevelHooksTimeout Windows silently removes the hook.

## What changes

- The callback only stores an atomic timestamp and calls CallNextHookEx;
  no allocation, no locks, no logging inside it.
- The hook thread is a locked OS thread that does nothing but pump messages;
  the watchdog and logging move off it.
- Measure callback latency (p50/p99) in a probe before and after; target
  p99 under 1 ms.

## Out of scope

- Which jobs get the hook (TASK-353).
