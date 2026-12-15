---
id: TASK-345
title: "logs/list: IDs on file lines, consistent colours, logs dir on stderr"
status: Done
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-15'
milestone: away core stable
milestone_id: m-5
dependencies: []
ordinal: 345000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-15

## Description

Make `away logs -l` / `away list --logs` and `away list` output consistent:

- `away logs -l` / `list --logs`: one line per log file with the job ID on that same
  line, then filename, bytes, directory basename (where the task was launched), and
  target name: `<id>  <filename>  <bytes>  <dir-basename>  <target>` (no separate
  job-id header/category; `-` for removed/unknown jobs); colour the job ID, log file
  and dir basename with the job's directory colour (same palette as `away list`; fall
  back to the job ID for removed/unknown jobs).
- `away list`: colour the job ID with the same directory colour as its `dir:` line.
- Both log listings print the logs root directory at the bottom via stderr
  (e.g. `<state dir>/logs`), not stdout.
- Preserve ordering, sizes, `--json`/`--logs` restrictions, no colour on non-TTY/
  NO_COLOR, and update spec §3 + tests.
- Follow-up: listing timestamp display as `2026-12-14-2351`; add `-v`/`--verbose`
  (works with and without `-l`; streams all matched log contents oldest -> newest,
  newest at bottom) and `-r`/`--reverse` (reverses content/list order, newest ->
  oldest); `-N` still selects newest single log; conflicts documented/tested.
Lane `PR-logs-list-ids`, worktree `../nvimos-away-team.ws/logs-list-ids`.
After merge: `make install`.
