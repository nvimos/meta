# ops session action log (auto-done in Log)

Status: Open proposal, not decided, not to be implemented yet. Backlog TASK-239.

## Why

When I finish verifying a task in Tasks, the last Verify box turns the status to Done by itself
(`auto_status`). The snackbar flashes "TASK-… is Done now (all boxes ticked)", the facet list drops
the row, and a moment later that note is gone. If I was mid-session and ticked several things, I
cannot later answer "what did I just complete?" without digging through Done or trusting my memory.

The Log mode (also called the console) already collects action reports from git work and repository
scans: stage, discard, a crawl of folders. It is the place that answers "what happened in this
session?" Auto-completing a task is exactly that kind of event, and today it never shows up there.

The goal is discoverability during a session: when Ops does something consequential on my behalf, I
can find it again in Log, open the detail, jump back to the task, and later copy what this session
did. Persistence beyond the process is nice later; the first cut can stay in memory for one run.

## The idea

When Ops auto-moves a task to Done because every build and Verify box is ticked, it also appends a
Log entry. The title names the task and says it was completed. Expanding the row shows detail that
includes a way to open that task again, plus a short account of what changed (from which status, that
it was automatic). The same Log list we already have; no new mode.

A small control on the Log page copies this session's action lines (at least these completion
events; see open questions for how wide that should go) to the clipboard, so I can paste them into a
note, a commit message draft, or a chat without retyping.

For now the log lives only in the running app (the same lifetime as today's `ActionQueue` reports
and `LogState` entries). Writing it into local state across restarts, and growing the same channel
to other session actions, are follow-ons the open questions call out.

In short: auto-Done becomes a first-class Log line with a task link and a way to copy the session's
actions; session-scoped first, durable later if we want it.

## Use cases

Cast: I am working the Ops planning in `nvimos-meta`. Task **TASK-239** ("session action log") sits
in the **Needs Test** facet with one Verify box left. The Log mode already has a few git reports from
earlier staging.

### I tick the last Verify box

I am in Tasks, on TASK-239's detail, Needs Test facet. I tick the last open Verify checkbox. Ops
writes Done, the snackbar still says the task is Done, and the row leaves Needs Test for Done. I
switch to Log (Alt to the Log icon, or whatever slot it has in my rail). At the top of the list is a
new line, something like `TASK-239 completed` (wording open), with the time. I open it: the detail
names the previous status (Needs Test), that the move was automatic from all boxes ticked, and a
control or path that opens TASK-239 again in Tasks.

### I want to remember what I finished this sitting

An hour later I am writing a short status update. I open Log, press the copy-session control, and
paste. The clipboard holds the completion lines from this run (and whatever else we decide belongs
in that export), newest or chronological — see open questions — so I can drop them into a message
without reconstructing the list by hand.

### I undo the auto-status

The snackbar still offers Undo. I undo; TASK-239 goes back to Needs Test. Whether Log grows a second
line ("completion undone") or edits/removes the first is open; either way I should not be left
thinking the task is still Done when I only look at Log.

### A task moves only to Needs Test

I tick the last build box while Verify boxes remain. Ops moves To Do / In Progress → Needs Test.
That is also automatic, but it is not "completed". Whether that gets a Log line is an open question;
this proposal's must-have is the Done case.

### Nothing special stays as today

Ticking a non-final box, manually setting status from the picker, git actions, and repo scans behave
as they do now. Log keeps clearing and folding the way it already does.

## How it works in Ops

### Where the event is born

`Workspace.toggleCheck` already calls `_autoStatus` after a successful tick. When that sets
`autoStatus` to an `AutoStatus(taskId, from, to)` with `to == 'Done'`, the same place (or the
Tasks view listener that already shows the snackbar) also records a session action for the Log.
Prefer recording next to the workspace write so a future non-UI caller still logs; the view keeps
the snackbar and Undo.

### What the Log shows

Today `LogState` turns `ActionQueue` `ActionResult`s and `ScanReport`s into `LogEntry` rows (title,
detail text, time, error flag). Completion events need the same shape, plus a way to carry a task
id for navigation. Options: a richer `LogEntry` (optional `taskId` / `onOpen`), or a dedicated
session-event list that `LogState` merges. Detail text alone is not enough if the link must be a
real tap target that calls the shell's existing `_openTask` / `onOpenTask` path (same jump Review
already uses).

### Copy

A button (and likely a key) on the Log header runs against the in-memory entries for this session,
formats them, and puts the result on the clipboard. `LogState.clear` already exists; copy sits
beside it without clearing.

### Persistence (later)

`Prefs` / `%APPDATA%/nvimos/state.json` already stores per-repo last-seen and rail order. A later
slice could append a capped ring of session actions there. Out of scope for the first build unless
we decide otherwise in the questions below.

## Open questions

**What else belongs in this channel on day one?** Only auto-Done, or also auto Needs Test, manual
status edits, archive, promote-to-task, and the git actions Log already has? I lean toward
auto-Done first, then other *automatic* task status moves, and treat "copy the whole Log" as the
way to export git lines without inventing a second list. If the copy button is only for
"completions", git rows stay visible in Log but out of that clipboard payload — that split needs a
decision.

**How does the task link work in the detail?** A tappable `TASK-239` (or the title) that switches to
Tasks and selects that task, recording a Nav back entry so the mouse back button returns to Log? Or
selectable text only for v1? I lean toward a real jump; otherwise "link" is just copy-paste of an
id.

**Exact title and detail contents.** Candidates for the title: `TASK-239 completed`,
`TASK-239 is Done`, `Completed TASK-239 — session action log`. Detail candidates: previous status,
that every box was ticked, proposal id if linked, path of the task file, wall time (already on the
row). What is minimum vs noise?

**Undo.** Log a compensating entry, remove the completion entry, or leave the completion and let
the task's current status disagree until the next event? Compensating entry is the most honest for
a session transcript; removing is tidier if Log is only "current outcomes".

**Copy format and scope.** Plain lines (`2026-12-01 14:02  TASK-239 completed (Needs Test → Done)`),
Markdown with task anchors, or JSON for tooling? Newest-first like the list, or chronological for
pasting into a narrative? All Log entries, or only completion-class events? One button for "copy
all" vs also "copy this row"?

**Keep the snackbar?** Log makes the event durable for the session; the snackbar is still the
immediate Undo affordance. I lean toward keeping both unless the snackbar feels redundant once Log
is trusted.

**Session-only vs write through to Prefs in v1.** You said session-only is enough for now, with
local state as a later option. Confirm v1 never writes disk, and whether a restart wiping the Log
(including completions) is acceptable.

**Badge or attention on the Log rail icon** when a new completion arrives while I am still in Tasks?
Useful for discoverability; easy to ignore if every git action also badged. Maybe badge only
completion-class events.

**Does "completed" mean only status Done, or also "left the Needs Test facet"?** Same write today;
if we ever auto-archive or move files on Done, should those be separate Log lines?

**Naming.** Mode stays **Log**; "console" is only a synonym in conversation. Any objection to
calling the clipboard control "Copy session" vs "Copy log"?

## Impact

- `nvimos-ops`: `Workspace` / auto-status path records a Log-facing event; `LogState` / `LogEntry`
  (and possibly `ActionQueue`) grow enough structure for a task link; `LogView` shows the link and a
  copy control; shell `onOpenTask` wiring from Log; tests that ticking the last Verify box adds a
  Log entry and that copy puts expected text on the clipboard (or a test double); PLAN.md Log and
  Tasks auto-status notes
- `nvimos-meta`: this change and TASK-239
- no backend / relay change for v1 (purely app-side session memory)
