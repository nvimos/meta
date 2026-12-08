# Keep Ops readable for humans

Tags: maintainability, ops, refactor
Status: Proposed, for TASK-269 through TASK-278. Not decided as a single ship; each task is a
small commit that stands alone.

## Why

Ops grew by shipping modes. The habits that made that fast now make the tree hard to hold in a
head: a few files pass a thousand lines, a key must be typed in three places, the two backends
drift unless someone remembers to check, and a handful of tests fail only when run with company.
None of that stops the app from working today. It does slow the next change, and it makes "done"
harder to trust.

The aim is maintainability and readability for a human (and for an agent that has to behave like
one). Correctness matters where the suite already claims to guard behavior: flaky greens, silent
`catch`, and Help keys that no longer match the handlers.

This change does not redesign the product. It does not merge the backends, swap state libraries, or
reformat the tree. It extracts, adds cheap checks, and fixes the trust gaps that make larger
extractions risky.

## The idea

Work in small steps, each reviewable in one pull-request branch:

1. **Guardrails first.** Name the files that must not keep growing. Audit bare `catch (_)` for
   cases that hide a failed load. Put a status on each open item in `bugs.md`. Write the file
   budget into `CLAUDE.md` so new work lands beside a giant, not inside it.
2. **Cheap correctness.** A test that catches Help / PLAN key drift. A few more
   `local_backend_parity` cases for high-traffic git ops. A decision on the known flaky tests
   (fix the race, or quarantine with a reason).
3. **Split the giants by concern.** Move private widgets and domain helpers into sibling files.
   Keep the public types (`AddIgnoreView`, `Workspace`, `LocalBackend`, …) so callers do not move.
   Behavior stays identical; the mode's existing tests are the gate.
4. **Shared focus and pane rules last.** One restore helper for Escape-from-dialog. Fix Directories
   `gi` while that code is open. A short pane-nav note next to the shared helpers, then an audit
   for clear drift only.

`PLAN.md` size is already TASK-268 (`ops-split-plan-md`). This proposal does not redo that split; it
only needs the Keys drift check to keep working after the split.

In short: stop the largest files from growing, prove the cheap correctness gaps, then extract one
concern at a time behind the tests we already have.

## Use cases

Cast: Mara maintains Ops. She opens a worktree for one task, runs a few test files, and merges when
green. Sam reviews the diff in Changes mode.

### Mara starts a small Add and Ignore tweak

She needs a new hover affordance on a row. Today she opens `add_ignore_view.dart` (about 1,270
lines), scrolls past key handlers and layout to find `_Actions`, and hopes her edit does not disturb
the filter or the side pane. With the extract (TASK-273), she opens `lib/ui/add_ignore/actions.dart`
(or the row file), runs `add_ignore_view_test` and `add_ignore_state_test`, and reviews a short
diff. The page file still owns keys and wiring.

### Sam reviews a key change

Mara adds `2gi` somewhere. Today Sam must remember Help's `keyTable` and the PLAN Keys table.
After TASK-270, a failing test names the missing chord before the branch is offered for merge. Sam
still reads the wording by eye; the test only catches absence and obvious drift, not prose quality.

### A CI flake burns an afternoon

`archive_fallback_test` fails with "Access is denied" one run in five. Mara reruns until green and
learns nothing. TASK-272 either makes the rename path retry-safe or marks the case with concurrency
and a one-line reason, so the next red run is treated as a real regression.

### Mara adds a git query

She implements it on `LocalBackend` and forgets the relay path. TASK-271's parity cases cover the
busy ops; a missing twin fails locally. Full surface parity stays a later stretch, not a gate for
this proposal.

### Nothing special

Everyday feature work in a mode whose files are already under the budget continues as today. No
new framework, no mandatory reformat, no forced move of untouched modes.

## How it works in the ops tree

### File budget

A short list in `CLAUDE.md` (Build notes or UI code): the current giants and the rule that new
UI for those modes goes in a sibling under `lib/ui/<mode>/` (or a named helper under
`lib/state/` / `lib/local/`). The list is updated when a split lands.

### Key drift

A unit test (and optionally `make key-drift`) that:

- collects chord labels from `keyTable` in `help_view.dart`
- collects chord cells from the PLAN Keys table (the `### Keys` section, or the file TASK-268
  moves it to)
- fails on chords present in only one side, with a small allowlist for known notation differences
  (`M-]` vs `Alt+[]`, `S-Tab` vs `Shift+Tab`) that are mapped explicitly

It does not parse every `KeySequence` in views in v1; handler coverage stays a review checklist
until a catalog exists.

### Parity

Extend `test/local_backend_parity_test.dart` one op per commit where practical: status shape, one
diff form, stage/unstage file, ignore read, planning path list. Prefer comparing normalized maps
over golden strings.

### Extractions

Pattern for each UI split:

- keep `*View` / `*ViewState` in the original path as a thin export or the page shell
- move already-named private widgets to `lib/ui/<area>/…`
- no behavior change; `make analyze` + the mode's test files

For `Workspace` and `LocalBackend`, prefer private libraries or part files / delegates behind the
same public class, so `Session` and modes keep their imports.

### Focus restore

A small helper used when a route or overlay closes: request focus on a labelled `FocusNode` the
mode registered, never leave an unlabeled modal scope holding Alt+[/]. Tests cover Escape after
Shift+P and Shift+C. Directories `gi` is fixed in the same focus pass or its own task if the repro
needs the live app.

## The user's thoughts (2026-12-08)

- The code itself is to be tightened, not only moved into more files. The project will be worked on a
  lot and cannot become bloated.
- Compressing the code is to be taken up now: dead code, wrappers, work done twice.
- The key catalog is to be built: one list of keys in the code that Help comes from. It answers the
  allowlist question below as far as Help goes.

### Shared with `ops-optimized-tests`

Tightening applies to tests and to the code they test alike: redundant work goes, behaviour and
checks stay. Get a second opinion from independent agents without the session's context. The test
half, with the goal for the suite's running time, is recorded there.

## Open questions

**How strict is the key allowlist?** A harsh compare will fail on every notation mismatch already
in PLAN vs Help. Lean toward an explicit map of aliases and a short allowlist, expanded only with
a comment, so the test teaches the mapping instead of going ignored.

**Part files vs real libraries for LocalBackend?** Parts keep one library type private; separate
libraries force `public` APIs. Lean toward separate libraries under `lib/local/` with `LocalBackend`
delegating, matching how `ignored_paths.dart` and friends already sit beside it.

**Does TASK-268 block the key-drift test?** No. Ship drift against today's `PLAN.md` `### Keys`;
when the plan splits, point the parser at the new Keys file in the same commit as the move.

## Impact

Touches `CLAUDE.md`, `bugs.md`, `lib/ui/add_ignore*` (and later changes/shell), `lib/tasks/workspace.dart`,
`lib/local/local_backend.dart`, `lib/state/changes.dart`, Help/PLAN key check tests, parity tests,
and a few focus tests. No intentional product behavior change except the listed bugfixes (`gi`,
Escape focus). Related: TASK-268 (PLAN split), existing flaky notes in `CLAUDE.md`.
