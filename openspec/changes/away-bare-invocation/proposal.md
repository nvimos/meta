# Away Team: bare `away` invocation

Tags: away, go, cli, make
Status: Approved, 2026-12-13
Builds on: `away-team`
Code: `ws/nvimos-away-team`

## Why

Running bare `away` today prints a terse usage error. The owner wants the
default command to be useful in place: when the folder has work away could
run, show it with the exact command that would schedule it; when it does not,
show the minimum needed to get started.

## Behaviour (approved 2026-12-13)

- Bare `away` (no arguments) NEVER schedules anything and never touches the
  store.
- With NO compatible make targets in the current directory: a one-line
  description of what away is, compressed usage (`away add <dir> <target>
  [VAR=value ...]`, `away list [-v]`), and a pointer to `-h`. Exit 0.
- With compatible targets: a header line, then one
  `away add . <target>` line per target — printed as commands, never run.
- Compatible = literal rule targets, the same shape admission accepts:
  pattern rules (`%`), suffix rules (`.c.o`), GNU special targets (`.PHONY`
  et al.), dot targets, and names containing unexpanded variables are
  excluded.
- Detection follows `include` / `-include` / `sinclude` directives into the
  included makefiles (targets are often defined there): relative to the
  project dir, absolute paths honoured, depth-limited (8) and cycle-safe;
  missing/unreadable includes are skipped, never an error. Wildcard/glob
  includes are out of scope for now.
- Full help stays at `-h`/`--help`/`help`.

## Status

- DONE, on main (commit f4ffee4, 2026-12-13, implemented by the PM directly
  instead of lane R1 — the lane was re-scoped and absorbed):
  - `internal/makefile.CompatibleTargets` + tests (includes, cycles, missing
    includes, special/pattern exclusion, no-Makefile error).
  - Bare invocation in `internal/cli` (bare.go, cli.go routing) + tests
    (targets listed with one-liners; brief help without).
- Open for a later lane: `--json` output for the bare listing, and glob
  include support.
