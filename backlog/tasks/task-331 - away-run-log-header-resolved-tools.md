---
id: TASK-331
title: 'away: run-log header records resolved make/sh, not the full PATH'
status: Needs Test
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-13'
dependencies: [TASK-327, TASK-332]
ordinal: 331000
priority: high
---

Written by: Muse Ember 1.1 Free (OpenCode), 2026-12-13

## Description

The per-run log header (`internal/runlogs` `Header`) records the full
parent `PATH` in its `path` field (`internal/tick/tick.go` fills it from
`os.Getenv("PATH")`). On the owner's machine that string is ~6.6 KB —
comparable to a short run's whole body — repeated in every log file (up
to 6942 retained per job), and nothing reads it back: it is write-only
forensic data whose one real diagnostic (which launch context ran this?)
is already answered by `pid`, `away` version, and the resolved tools.

Replace `path` with the resolved tool provenance actually used for the
run: the `make` executable path and the `sh` path (or its directory)
that the runner resolved — a few dozen bytes. Resolution comes from
TASK-332's resolver (config list → PATH → built-in known locations).

Owner decision 2026-12-13 (option 2 of the presented choices): replace,
do not merely delete — if a future failure again smells like the wrong
shell, the header should say which `sh`/`make` ran, not dump the
environment that preceded them.

## Verify

- [ ] New headers carry resolved `make`/`sh` paths and no `path` field;
      a header line is < 1 KB even with a huge inherited PATH.
- [ ] Old logs (with `path`) still stream via `away logs <id>` unchanged
      (nothing parses the field back; pin with a fixture).
- [ ] Spec section 3 run-logs paragraph updated in the same commit
      ("only environment variable recorded is parent PATH" sentence
      replaced); runlogs/tick tests updated, temp dirs only.

## Change

`openspec/changes/away-config/` (proposal, "Technical" — runlogs bullet).

## Done (2026-12-13)

Merged as `9745900` (`PR-header-tools`; builder muse-ember, review
subq-savant VERDICT merge with git-relative provenance tier fixed,
verifier iceman PASS 4/4); installed `v1.0.0-dev-g9745900`. Headers now
record resolved `make`/`sh` (slash-separated, omitted on miss) and no
environment data — PM smoke header 285 bytes vs ~6.6 KB PATH before.
Old logs with `path` still stream unchanged.
