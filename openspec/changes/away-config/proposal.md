# away-config: one config file for tool locations, dumped and set from the CLI

Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).
`nvimos-away-team/.prompts/2026-12-13-2226-review-muse-away-config.md`;
points folded in, see Reconciliation). Tasks: TASK-331 (run-log header
provenance), TASK-332 (known tool locations), TASK-333 (this command).
Builds on TASK-327 (scheduled runs need Git's `sh` reachable).

## Why

Away launches `make` and relies on a POSIX shell (`sh`) being reachable for
recipes. Where those tools live differs by launch context (interactive
shell PATH vs Task Scheduler registry PATH) and by machine. Today the only
fallback is one hardcoded Git location (`%ProgramFiles%\Git\usr\bin` in
`withPOSIXShell`, TASK-327), which misses per-user and portable installs
and every other tool. When a tool is not found the failure surfaces inside
a recipe, far from the cause.

This proposal adds one user-editable config file holding the candidate
locations for each external tool away needs — `sh`, `make`, `pwsh`
(and `powershell`), `cmd` — with built-in known-location defaults, and a
`away config` sub-command to dump the effective config and set values.
When a tool is not on PATH, away then looks in the configured list, then
the built-in list.

## What I do and see

I run `away config` and see the effective config as JSON: the search lists
for each tool after merging file values over the built-in defaults. If no
config file exists yet, the command first writes one seeded with the
built-in defaults (so there is always a real file to edit), then prints
it.

I run `away config set tools.sh C:\tools\Shuttlecraft\usr\bin\sh.exe` and
the value lands in `<state dir>\config.json`; from then on, scheduled runs
find `sh` there even when Task Scheduler's PATH has no shell at all. I run
`away config get tools.make` to see the one effective value, and
`away config set tools.make` with no value to append a search location.

Each run's log header records the resolved `make` and `sh` paths that were
actually used (TASK-331) — a few dozen bytes replacing the full inherited
PATH, which was ~6.6 KB on this machine and repeated in every log file.

## The command

- `away config` — if `<state dir>\config.json` is missing, write the
  default config (built-in lists, see below) and print the effective
  config JSON to stdout. Exit 0. Never touches a corrupt existing file:
  unreadable or wrong-schema config is a loud error (exit 1), in the
  store's quarantine spirit, never silently reset.
- `away config get <key>` — print the effective value (JSON for lists).
- `away config set <key> <value>` — set one key in the file (creating it
  from defaults first when missing), print the new effective value.
  For the tool-location lists, `set` with a single path *replaces* the
  list; `set <key> +<path>` appends. (Exact grammar is the implementer's
  to pin in tests; the proposal pins only: a value is one path, it is
  stored verbatim, and the printed output is what was stored.)
- Unknown keys are usage errors (exit 2). Keys are fixed by the schema —
  this command manages tool locations, it is not a general settings bag.

## Config file

`<state dir>\config.json`: `{"schema_version": 1, "tools": {"sh": [...],
"make": [...], "pwsh": [...], "powershell": [...], "cmd": [...]}}` — each list holds candidate
*executable paths* in search order (a directory entry means "the tool
inside that directory"; the implementer pins one reading and tests it).
Additive within schema 1: unknown fields are refused with a loud error
rather than dropped, so an older away never silently eats a newer file.

## Resolution order

For each tool, first hit wins:

1. The config file's list for that tool (user override — must beat PATH,
   or it could never correct a wrong PATH hit).
2. `PATH` lookup (`sh.exe`/`make.exe`/...), as today.
3. The built-in known locations below.

This reverses the casual "PATH first, then the list" for the *configured*
list only; built-in defaults stay a last resort after PATH. Flagged here
for the fresh-context review: if the owner wants PATH strictly first,
config entries could only add locations, never override — say so in
review.

Built-in known locations (Windows; other platforms get PATH + config only):

- `sh`: `%ProgramFiles%\Git\usr\bin\sh.exe`,
  `%ProgramFiles(x86)%\Git\usr\bin\sh.exe`,
  `%LOCALAPPDATA%\Programs\Git\usr\bin\sh.exe`,
  `C:\tools\Shuttlecraft\usr\bin\sh.exe`, `A:\bin\sh.exe`
  (the last two are this owner's machines; they ship as defaults because
  away runs on the owner's systems first — D30 — and the config file is
  where any other machine overrides them away).
- `make`: the same directories with `make.exe` (add-time resolution
  already stores the found path per job; this list is the add-time
  fallback when PATH has no make).
- `pwsh`: `C:\Program Files\PowerShell\7\pwsh.exe`,
  `%LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe`; `powershell`:
  `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`.
- `cmd`: `%SystemRoot%\System32\cmd.exe`.

The `%ProgramFiles%`-style entries are expanded at lookup time from the
environment, never baked from the build machine.

## Why `sh` stays the recipe shell (and pwsh/cmd are located, not imposed)

GNU make recipes are POSIX-shell text: `$(shell ...)` quoting, `&&`,
pipes, and the Unix tools in `%PATH%` are the contract every away-managed
Makefile already assumes (spec OPEN-1: Git Bash GNU make, POSIX recipes).
PowerShell and cmd.exe are different languages; silently running a POSIX
recipe under either is how TASK-327's scheduled runs died. So away keeps
*locating* `sh` (the whole point of the lists above) and never chooses
pwsh/cmd as a recipe shell by itself. A Makefile that sets
`SHELL := pwsh` (or similar) still gets exactly that — make owns the
choice, away owns finding the interpreter make asked for. Locating
`pwsh`/`cmd` here serves Makefiles that invoke them explicitly and tools
away itself may shell out to later; it does not add a shell fallback.

## Technical

- New `internal/toolpaths` (name is the implementer's): pure resolution —
  given config + env + filesystem probes (injected in tests), return the
  first existing executable per tool. `runner.withPOSIXShell` becomes a
  consumer: prepend the resolved `sh` directory (or set `SHELL` to the
  resolved path if the review prefers that seam — pin one in tests).
- `internal/cli/config.go`: `away config` per the command spec above;
  help stacks (`-h`/`-hh` lines, `task` or a new section placement —
  implementer pins, reviewer checks), spec section 3 + a new section-10
  config bullet in the same commit, completion flag/key tables.
- `internal/runlogs`: `Header.Path` (full parent PATH, ~6.6 KB on the
  owner's machine) is replaced by resolved `make`/`sh` provenance
  (TASK-331); old logs keep their field and nothing parses it back today.
- Config load failure (corrupt/wrong schema/unreadable) must never break
  unrelated commands: resolution falls back to PATH + built-ins and logs
  `config_unusable` loudly to `away.log` — only `away config` itself
  exits 1 on a bad file it was asked to manage. (Flagged for review.)
- No third-party dependencies: JSON via stdlib, like the store.

## Reconciliation

Fresh-context review 2026-12-13 by muse-ember-1.1-free (archive:
`nvimos-away-team/.prompts/2026-12-13-2226-review-muse-away-config.md`).
VERDICT revise-first-lite; all points folded in, no OPEN-DISAGREEMENT
remains. Flint verifies the implementation afterwards (backlog).

Decided (the three questions this draft flagged):

- Resolution order is config list → PATH → built-ins (TASK-332 box;
  `toolpaths.Lookup` already implements it). Stale entries are skipped
  by the exists probe and can never shadow a working PATH hit.
- Corrupt config: `away config` exits 1 and never resets the file;
  every other command falls back to PATH + built-ins and logs
  `config_unusable` once per process (TASK-333 box; once-per-process
  refinement from the review so tick cannot spam away.log).
- PATH-prepending in `withPOSIXShell` beats setting `SHELL` (TASK-332
  keeps the existing seam; a Makefile's `SHELL :=` stays respected).
  The config-resolved `sh` directory goes first on the PATH even when
  PATH already holds an `sh`.

Implementer pins from the review (tests must pin these):

- Config entries are tried as a file, then as a directory holding the
  tool (the reading `toolpaths.Lookup` already implements).
- Five tool keys: `tools.sh`, `tools.make`, `tools.pwsh`,
  `tools.powershell`, `tools.cmd` (the schema JSON above gains
  `powershell`; the resolver treats it as its own tool).
- `set <key> <path>` replaces the list with `[path]`; `set <key>
  +<path>` appends; `set <key>` with no value is a usage error
  (exit 2). Output prints exactly what was stored.
- Missing file → defaults written, then printed; a partial file's
  effective view fills missing tools from built-ins without writing
  back. Resolution tier 1 is the file's list per tool; built-ins stay
  tier 3 after PATH.
- Unknown fields or wrong `schema_version` = unusable config.
  `%VAR%` entries are stored verbatim and expanded at lookup time.
- `config` joins the existing `task` help section (no new section);
  spec section 3 + section 10 bullet, help stacks and completion
  tables land in the same commit.
