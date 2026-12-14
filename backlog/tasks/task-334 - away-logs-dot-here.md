---
id: TASK-334
title: "show logs of the current folder's jobs"
status: To Do
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-14'
dependencies: [TASK-330]
ordinal: 334000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-14

## Description

Every log command needs a job id, but in a project folder the job is usually
known - typing `away logs .` should mean "the job defined in this folder",
the same way `away list .` already restricts the list. `.` is the only new
selector; ids and prefixes keep working unchanged.

Pinned behaviour:

- The folder's jobs are the store jobs whose `dir` is exactly the current
  folder (no subfolders, same `jobsInDir` rule as `away list .`), taken from
  `st.Load()` + `os.Getwd()`.
- Exactly one job in the folder: `away logs .` is byte-for-byte
  `away logs <id>` - the newest log body, no extra header, and the same
  `-N` selection (`logs . -1` = `logs <id> -1`, `away logs: showing -<k>`).
  A job that never ran shows the existing `no run log recorded for <id>`
  line, exit 0.
- Several jobs in the folder: there is no single log to show, so
  `away logs .` prints the grouped file listing - stdout byte-for-byte
  `list --logs .` - and one hint line on stderr after it:
  `away logs: <n> jobs in this folder; name one to read a log`. Exit 0.
  `logs . -N` in that case is a usage error (exit 2) - name a job to read
  a log.
- Zero jobs in the folder: `no jobs in this folder`, exit 0, no state
  created.
- `away logs -l .` prints the grouped file listing restricted to those
  jobs, byte-for-byte `list --logs .` (folder jobs with no files omitted;
  none at all: `no run logs found`, exit 0).
- Orphan log directories (no store job) never appear for `.`; removed jobs
  keep showing up in the unrestricted `logs -l`.
- `.` is literal only (not `./`, `..` or a path) and cannot collide with a
  job id: ids are 6 hex characters. `logs . --prune --keep N` is a usage
  error (prune is already global and takes no id).
- A store or read error is reported as today (`away logs: <err>`, exit 1).

Out of scope: subfolder matching, paths as selectors, `--json`, changes to
selection, retention or pruning, and short job numbers (still only a
proposal, `away-list-here`).

## Verify

- [ ] One job in the folder: `logs .` output equals `logs <id>` exactly;
      `logs . -1` equals `logs <id> -1` including the showing line and the
      clamp; a never-run job shows the no-log line, exit 0.
- [ ] Two jobs in folder A and one in folder B, fabricated logs: `logs .`
      from A prints stdout equal to `list --logs .` (A only, headers +
      files) plus the stderr hint naming 2 jobs; `logs -l .` prints the
      same stdout with no hint; `logs . -1` exits 2.
- [ ] `logs -l .` equals `list --logs .` byte-for-byte, including a folder
      job with no files (omitted) and the empty case (message, exit 0).
- [ ] Empty folder: exit 0, `no jobs in this folder`; `logs . --prune
      --keep 1` and `logs . -l -1` exit 2; `logs <id>` unchanged.
- [ ] Spec section 3 (`logs` paragraph/usage line), `logs` command help,
      stacked help (`-hh`/`-hhh` state section line), and the `logs`
      completion candidates (`.` offered with the job ids) updated in the
      same commit; tests use temp state + `os.Chdir` (list_dot_test.go
      pattern) and `writeRunLog`.

## Change

No openspec proposal: small follow-up to the merged TASK-330 log listing
(the `list --logs .` restriction already exists and is reused), same as
TASK-330 was a follow-up to `away-run-logs`.

## Done when

`go vet ./...` and `go test ./... -count=1` pass, the builder reports the
commands and output it read, the lane gets a cross-model review and an
independent verifier PASS, it is merged `--no-ff`, and the box above is
ticked in `away-tasks.md`.
