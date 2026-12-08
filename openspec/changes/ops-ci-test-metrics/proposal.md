# Keep CI test times and coverage, and report on them

Tags: ci, tests, ops
Status: Proposed (2026-12-08), from the user's feature request; first part being built on
`PR-ci-metrics`. Nothing reaches storage until the bucket and the secrets exist.

## Why

What a CI run measures is gone when the run is. Artifacts expire, the log is not queryable, and so
nobody can say whether the suite got slower this month, which test is flaky, or whether coverage
moved. Committing the numbers to the repository would bury the code's history under them.

## The idea

Each test job writes one small JSON file about its run and sends it to a Cloudflare R2 bucket. A
scheduled workflow reads a period's files and writes a weekly, monthly or yearly report back to the
bucket, as Markdown and CSV.

It builds on `ops-test-timings`: the runs already produce Flutter's machine-readable report, and the
script that folds it knows each test's file, name, time and result.

## Use cases

Mara opens last week's report. The suite's total time went up, and the list of largest regressions
names two tests that a change on Tuesday made slow.

A test failed once on macOS and passed on the rerun of the same commit. The report counts it as
flaky and names it, so it is not forgotten with the green rerun.

R2 is unreachable one evening. The tests pass, the job logs one warning, the build stays green.

The token is old. Mara follows the written steps: new token for the one bucket, replace two secrets,
revoke the old one.

## How it works

### One file per job

`timings/YYYY/MM/DD/<run id>-<attempt>-<system>.json`: run id, attempt, commit, branch, workflow,
system, UTC time, each test's name, suite, duration and result, and coverage per file with a total.
The attempt keeps a rerun from overwriting the first try, which is what shows flakiness.

### Upload

A step after the tests, also when they failed (`if: always()`), using the `aws` tool the GitHub
runners carry, against the R2 endpoint. It cannot fail the build. Without the secrets
(`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT`, `R2_BUCKET`) it says so and does
nothing, so forks and the time before setup stay quiet.

### Reports

A scheduled workflow: median and p95 per test and suite, total runtime over the period, flaky tests
(pass and fail on the same commit), coverage over time, slowest tests, largest regressions. Written
to `reports/weekly/`, `reports/monthly/`, `reports/yearly/`. The report code reads a folder, so it is
tested without any bucket.

### Coverage

Flutter gives line coverage (`flutter test --coverage`, an lcov file). It does not give function
percentages, and branch coverage needs its own switch. First step: lines only.

## What the repository being public means

Secrets are not given to workflows from forks, so outside pull requests upload nothing. Test names
and file paths are public already. The bucket itself should stay private; a public bucket address
would publish every report.

## Not in this change

- dashboards
- changes to what the tests check
- times from developers' machines (they stay in `%APPDATA%`)

## Open questions

**What does coverage cost?** It slows a run, and the suite's speed is a sore point. Lean: collect it
on one system (Linux) and only on `main`; measure the added time before keeping it.

**Which runs are recorded?** The request says every run on `main` at least. Lean: `main` only at
first; branches add noise to the trends.

**How long is raw data kept?** The request suggests for good, as storage is small at this size. Open.

**Who reads the reports, and how?** Dashboard download, or a separate read-only token. Open.

## Needs the user

A Cloudflare account with R2, the bucket, a token limited to that bucket, and the four repository
secrets. Until then the upload and the report workflow cannot be proven end to end.

## Impact

`.github/workflows/test.yml`, a new scheduled workflow, one or two scripts in `tool/` with tests, and
a short document on reading reports and rotating the token. No app code.
