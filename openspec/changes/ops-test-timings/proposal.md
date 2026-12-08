# Record test times, ask later

Tags: tests, ops, tooling
Status: Proposed (2026-12-08). Nothing built.

## Why

To find out what is slow, someone runs the suite again. On this machine that is 16 minutes or more,
and the numbers are gone when the terminal closes. The measurement of 2026-12-07 was a one-off with
raw files in a scratch folder.

The user's thought (2026-12-08): instrument the tests the way the Neovim config does, so that one
run leaves data, the next run adds to it, and it can be queried later without running the tests.

## What the Neovim config does

From `tests/helpers/timing.lua`, `run-tests.lua`, `show-timings.lua` and `slow-tests.lua`:

- every case is timed on every run, however few cases the run has
- `timings.json` in the editor's state folder keeps per case: number of runs, last time, and an
  average where the newest run counts 30%, so a case that got faster shows it after a few runs
- a skipped case records nothing; a timed-out case counts with its timeout
- `make timings` prints the recorded times, slowest last, and hides the fast ones unless asked
- `make slow` lists the cases over their cutoff (3 s by default); these are left out of the default
  run, and `make gather` runs everything again
- `failed.json` keeps what failed last, and `make failed` reruns just that

## The idea for Ops

**Record.** `tool/test.ps1` (behind `make test` and CI) adds Flutter's own JSON file reporter
(`--file-reporter json:<file>`) to every run. No test changes. When the run ends, also after a
failure, the events are folded into the store. A run of one file updates that file's cases and leaves
the others as they were.

**Keep.** Under `%APPDATA%/nvimos/test-times/`, beside the snappy records, never in the repository:

- per case: file, name, runs, last time, weighted average (newest 30%), last result, when
- per file: the same, plus the time before its first test starts (compiling and loading), which no
  case shows
- one line per run: date, commit, machine, how many files at once, how many tests, wall time

**Ask.** A script that only reads the store: slowest cases or files, a filter by name, what failed
last, and how one file's time moved over the runs. It starts no tests.

## Use cases

Mara changes the merge code and runs `local_merge_test`. The run records its times. A week later she
wants to know what to speed up next: she asks for the ten slowest files and gets them at once, each
with its age, without running anything.

After a speed-up she runs the one file again and sees the last time beside the average.

A test failed yesterday under load. She asks what failed last and gets the names.

## What a time means here

- files run side by side, so a busy machine inflates every number; the run line keeps the worker
  count, and one run is not proof of a gain
- a bare `flutter test <file>` does not pass the script and records nothing; `CLAUDE.md` would say
  to go through the script
- a killed run records the cases that finished

## Not in the first step

- leaving slow cases out of the default run, as the Neovim config does: it changes what `make test`
  checks
- counting git processes per test
- collecting CI's times in one place

## Open questions

**New Makefile targets?** Targets need the user's word. Lean: `make test-times` for the questions
(`make timings` already means the app's UI timings). Without a target, the script is run directly.

**Slow cases out of the default run, later?** It makes the everyday run short and lets a slow case
rot unrun unless something runs all of them. Open; decide after some weeks of data.

**Rerun what failed?** Cheap once the results are stored (`failed=1`). Open.

**CI's times?** Each job could upload its record as a build file, to compare the three systems. Open.

## Impact

`tool/test.ps1`, one new script in `tool/`, a few lines in `CLAUDE.md`, and the targets if wanted.
No app code and no test code. Related: `ops-optimized-tests` (what to make faster).
