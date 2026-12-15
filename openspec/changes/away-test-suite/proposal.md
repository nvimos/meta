# away-test-suite: improve the away test suite (measure, split, clean up)

Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).
in `nvimos-away-team/CLAUDE.md`.

## Why

The away test suite has hanging packages under a 15 s timeout and slow
real-process tests in the default run. The goal is to keep
`go test ./... -timeout 15s` green and fast while keeping the checks the same.

## What I do and see

`make test` runs the fast default suite in under ~15 s; `make test-slow` runs the
extended suite (real-process, edge cases) on demand. Temp-folder counts are
unchanged after a run. No hung tests.

## Principles (adapted)

- Measure first; no guessing what is slow.
- Two suites: default fast, extended behind `//go:build slow`.
- No planting bugs in everyday work (at most a planned CI effort).
- No sacrifice of quality: checks stay the same.
- Tests prove behaviour, not restate code.
- `t.TempDir()` only; verify temp-folder count unchanged before/after.
- `t.Parallel()` unless shared state; then run alone.
- A test < 1 s; > 5 s means fix or ask.
- Clarity over brevity.
- Mock the process runner and Task Scheduler (seams); replace real sleeps with
  testing/synctest where deterministic.
- Lowest level that shows the mistake, then one integration test.

## Tasks (small; group only when sensible; ordered by measured impact)

### A. Measure + cache (infra, touches all)

- A1. Baseline timings recorded (doc-wip/test-timings.2026-12-14.md).
- A2. Cache fakemake: build once, reuse if source unchanged; keep <=4 cached
  versions (LRU by mtime); `make clean` removes all cached copies; never commit
  a prebuilt. Add FAKEMAKE_BIN env override so `buildFake` skips the build.
- A3. `make test` (15s) and `make test-slow` (slow tag, 300s) — done.

### B. Mock process runner (biggest win: cli, runner)

- B1. Define a Runner interface (seam) in internal/runner; production uses
  exec; tests inject fakes.
- B2. Convert cli add/run tests to use the mock runner; remove fakemake spawns
  from default suite (keep real-process cases behind slow).
- B3. Convert runner tests to use the mock; remove remaining real spawns.

### C. Mock Task Scheduler (big win: sched, tick)

- C1. Define a Scheduler interface in internal/sched; production uses
  schtasks; tests inject fakes.
- C2. Convert sched tests to mock; remove real schtasks calls.
- C3. Convert tick tests to mock scheduler; gate real-sched cases behind slow.

### D. Time control (medium win: tick, runner)

- D1. Replace real sleeps/settle with testing/synctest where the code uses
  time.Sleep/time.After; only where deterministic.
- D2. Make settle delay injectable (already is via SettleDelay); default 1ms in
  tests, keep production default.

### E. Parallelism (medium win: all)

- E1. Add t.Parallel() to independent tests; mark shared-state tests.
- E2. Run `go test -race` under WSL for runner, sched, store, tick.

### F. Slow-tag gating (already started)

- F1. Move remaining heavy real-process tests behind slow (done for cli add,
  runner race, tick hang, store concurrent-adds).
- F2. Review each package: anything >1s that is not a correctness check goes
  behind slow.

### G. Cleanup

- G1. Ensure all temp dirs via t.TempDir(); verify count unchanged.
- G2. Remove artifacts from killed runs (make clean + test teardown).

### H. Review + merge

- H1. Verifier runs full default suite + race; merge --no-ff as soon as green.

Notes for agents:
- Work in a worktree; max 2 concurrent; commit per logical change; never push.
- Run one package at a time, not the whole suite.
- Time before and after; report numbers.

## Out of scope

- Changing production code behaviour beyond testability seams.
- CI pipeline setup (separate task).
- Planting bugs in everyday work (ruled out).
- Committing a prebuilt fakemake (too early; will change a lot).