# away-active-processes: list active jobs and their spawned processes

Tags: away, cli, processes, kill
Status: Open proposal (Project Director, 2026-12-17). Not approved.
Task: TASK-395 (project:away, milestone release26).

## Why

`away list` shows job state and `run_pid`, but not the processes a running
job has spawned (`make`, `ffmpeg`, agents, grandchildren). There is no quick
way to see what is actually running under each active job or to copy the
commands that would kill those processes.

## What I do and see

I run `away ps` and see every active job with its spawned process tree
(job id, folder, target, then each process's pid, parent pid and name or
command line). When I add `-k`, the command prints only the kill commands,
one per line, so I can copy or pipe them.

## Behaviour

- Command name: `away ps` (final name open until approval).
- Lists active jobs that are running, from the job store and live process
  snapshot. Each job shows its run process and every descendant process
  spawned by it.
- Optional `-k` prints only kill commands, one per line, with no headers,
  colours or extra text.
- Windows command per process: `taskkill /T /F /PID <pid>`.
- Linux and macOS command per process: `kill <pid>`.
- Exit 0 with no output when no active job processes exist.
- The `away ps` process itself and its ancestors are never listed.

## Platform

- Current implementation targets Windows only for process discovery and
  parent/child tree lookup.
- Linux and macOS keep the `kill <pid>` output form for when process
  discovery is added; no Unix process discovery is required now.

## Technical

- Add a platform adapter for listing processes and building child trees,
  alongside the existing platform-specific process code in `internal/terminate`
  or a small new `internal/proc` package.
- Read active running jobs from the existing job store (`running_since`,
  `run_pid`); reuse the existing liveness/PID+creation checks.
- Add `away ps` to `away-spec.md` section 3, help text, completion, and tests
  with a fake process table seam.

## Not in this change

- Killing processes (use `away stop` or `away terminate`).
- Listing finished or historical runs.
- Unix process discovery and tree lookup.
