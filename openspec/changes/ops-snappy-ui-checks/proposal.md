# snappy UI checks: responsiveness as a test that fails

Tags: performance, tests
Status: In Progress, for TASK-225. Built 2026-11-28 (`make snappy`, `make snappy-app`); verify
2.1, 2.2 and 2.5 are left.
Milestone: release26
Milestone-Id: m-0

## Why

Moving through the Tasks list was slow enough to feel broken. On a project with 62 open tasks, every
Up / Down or click on a task took a visible moment before the highlight and the detail followed.
The app's own timing log agreed: `input.click→frame` had a p95 of 615 ms.

Finding out why took a debugging session (2026-11-28): a throwaway widget test on a copy of
`nvimos-meta` (192 tasks), a CPU profile through the VM service, and counting what rebuilt. It
found two things:

- **Per-read parsing.** `Task.labels`, the checklists, and `Change.taskId` / `status` / `stage`
  were getters that parsed the front matter or the proposal again on every read; `taskId` built a
  `RegExp` per call. The sidebar's Inbox count walks every task, change and branch through them:
  15 ms per build, the label counts another 4.5 ms. The sidebar is built on every cursor move.
  Fixed in that session (parsed once, counts cached until the data changes).
- **The whole view rebuilds on a selection.** A cursor move rebuilds the entire Tasks view, about
  4,400 elements, the sidebar included, and builds the new task's detail panel from scratch. After
  the first fix a `j` press still took about 150 ms p50 in the widget test (up to 380 ms). Not
  fixed yet.

Both are the kind of bug CLAUDE.md already warns about (proportional work), and both came back
after earlier passes on other modes. A rule in a document does not stop the next getter from
parsing per read. A test that fails does.

## The idea

Responsiveness becomes a maintained check, run while developing, not a session of debugging when
it already hurts. A fixed, realistic data set is the input; a set of tests drives the interactions
a user does all day and fails when one costs more than its budget.

### The fixture

A snapshot of a real project's planning data: today's `nvimos-meta` with its 192 tasks, its
OpenSpec changes, the milestones and the branches. It is checked in as one blob and unpacked into a
temp repo for the test (through `keepForCleanup`, like every test repo).

Two ways to store it:

- **The files** (a zip of `backlog/`, `openspec/`, `milestones.md`, `index.tsv`, plus a list of
  branch names with dates). The test reads them through the real load path, so the parse cost is in
  the measurement too, and the fixture can be refreshed from the project with one command.
- **The parsed workspace as JSON.** Faster to set up and needs no Neovim, but it skips the parser
  and goes stale the moment the model changes shape.

The files are the better choice: they keep the parse path in the measurement, and they survive
model changes. The fixture is refreshed on purpose (a `make` target), not on every run, so the
numbers stay comparable.

The files are stored as plain, pretty-printed JSON, each file's text as a list of lines
(`test/fixtures/tasks_snappy.json`), not compressed. A compressed blob can't be read in a diff, in
Ops or with grep, and every refresh would add a whole new object to the repo; git compresses and
deltas text by itself, so plain JSON costs about the same and a refresh shows as a normal,
line-by-line diff. Only what the Tasks mode parses goes in: the config, the task files, Backlog.md
milestone files, the living specs, and of each change its proposal, tasks, design and spec deltas.
`backlog/docs/` (never read), `legacy/` (out of these checks, leaving the app) and other notes in a
change folder stay out.

The checks measure structure, not prose. What is counted, listed and linked, and how many widgets
a detail panel builds, follows the front matter, the headings, the checklists and the number of
lines; how long a prose line is barely matters. So every file keeps every line and its structure
verbatim (front matter, headings, checklist items, `Status:` / `Milestone:` lines, fences, table
rows, blank lines), and each prose line is cut to its first words, at most 40 characters, with its
indentation and list marker. The three longest task files and the two longest proposals stay whole:
the worst-case detail panel. It also keeps the project's notes out of the test fixture. That leaves
299 files, 576 KB (842 KB with full prose; the first gzipped version held 688 files, 1.25 MB of
JSON); checklist items, kept whole, are the largest part after the line overhead.

### What is checked

The Tasks mode first. Each of these views:

- Inbox
- Open tasks
- To Do, In Progress, Needs Test, Done, Dropped
- All tasks
- Changes
- Milestones

Legacy notes are left out: they won't be in the final app.

In each view, these interactions, measured from the input to the painted frame:

- cursor move (`j` / `k`), a few in a row
- a click on a row
- opening the detail (Right into the panel)
- switching to the view from the sidebar

Other modes follow once the Tasks checks are in place; the harness is the same.

## How to run it: three options

### a. Timing in a widget test

What the debugging session did (`test/tasks_move_timing_test.dart` in the frontend): pump the view
on the test clock, send the key, `pump()`, and time it with a `Stopwatch`.

- runs in `make test`, a few seconds
- measures debug JIT cost, several times what the release app costs, and noisy: the same move
  varied from 120 to 380 ms
- a threshold must be loose to not flake, so it catches a 10x regression, not a 2x one

### b. Structural budgets

Count work instead of time, so the result does not depend on the machine:

- widgets rebuilt per interaction (`debugOnRebuildDirtyWidget`)
- elements mounted per interaction (a new detail panel is expected, a new sidebar is not)
- calls of the expensive functions: `inbox()`, the parsers, `rows()` rebuilding
- derived data kept: after a cursor move `rows()` and the sidebar counts are `identical` to before

Deterministic, so it can gate `make test` without flaking. It doesn't say how long something
takes; it says the cascade stayed small, which is what goes wrong.

### c. Frame timings in the real app

A profile-mode `integration_test` on the Windows app: start it on the fixture, drive the same
interactions, read `FrameTiming` (build and raster per frame) or `traceAction`.

- closest to what the user feels
- slower (a profile build) and machine-dependent: a separate target, `make snappy`, not
  `make test`

### Recommendation

A mix:

- **b** as the gate in `make test`: it fails on the bugs we have actually had (a cascade, a
  per-read parse), on any machine
- **a** with generous thresholds and a printed table per view and interaction, so a run shows where
  the time goes and a big regression still fails
- **c** now and then, before a release, as `make snappy`; its numbers are the ones the thresholds
  are eventually set from

## Thresholds

Open; these are starting numbers, tightened as the code gets faster:

- profile mode (c): a cursor move fits one frame, **16 ms**; a click or a view switch **50 ms**
- widget test (a): a cursor move under **100 ms** p50 on the fixture to start (it is about 150 ms
  today), lowered as the rebuild is narrowed
- structural (b): a cursor move rebuilds no sidebar entry, recomputes no row list and no count,
  and mounts nothing outside the list rows and the detail panel

## Technical notes

- Reuse the debugging test's pieces: `bigPlanRepo` / a fixture unpacker, `TestNvim`, the
  `debugOnRebuildDirtyWidget` counter, and the VM-service CPU profile (behind a flag, for
  diagnosing a failure, not for the gate; it needs `--enable-vmservice` and `vm_service` as a
  dev dependency).
- Tests that point the app at a repo set `APPDATA` to a temp folder, or `Prefs` and `UiTiming`
  write into the user's `%APPDATA%/nvimos`.
- `UiTiming` spans `tasks.move` and `tasks.select` with `markPainted()`, as the shell and Add and
  Ignore have, so `make timings` shows the same interactions from the real app.
- Follow-up found by the session: a selection-only notice should rebuild only the list rows and
  the detail panel, not the sidebar or the header (a separate listenable for the selection, or the
  sidebar behind its own `ListenableBuilder` on data notices only). The structural budget for a
  cursor move pins it.
- The fixture refresh copies the planning files and the branch list from a project; it never
  writes there.
