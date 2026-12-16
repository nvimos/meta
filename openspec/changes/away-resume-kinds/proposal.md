# away-resume-kinds: agent resume jobs and script resume jobs

Tags: away, loop, resume
Status: Approved (Project Director, 2026-12-16). Milestone release26. Its tasks are in
`away-loop-guard` (TASK-383..386); the open questions below stay open.

## Why

- A resume job is run again while it says `remaining work = yes`.
- Two kinds of job do this, and they fail differently.
- Loop rules written for one kind do not fit the other: D38 compared output,
  which works for a script and never for an agent (job 3g: 570 runs, 570
  distinct endings).

## The two kinds

| | script resume job | agent resume job |
|---|---|---|
| Example | convert the next batch of files | `make away-resume wet=1` |
| Output | same input gives same text | wording changes every run |
| Cost of a loop | time, CPU | paid tokens |
| Count comes from | the script's own work | checkboxes in `away-tasks.md` |
| Stuck looks like | identical output | same open boxes, "nothing to do" |

## Rules for both

- The status line stays `remaining work = yes|no [count=N]`.
- 3 completed runs without a lower count stall the job (D61, TASK-376).

## Agent jobs

- The prompt must say how to end a run that cannot progress. `away-prompt.md`
  asks for one task at a time but has no rule that stops the loop.
- Open: how blocked boxes are marked (waiting for a decision, date in the
  future) so they are not counted as remaining.
- Open: a fixed report block at the end of every run, for comparison:
  `result: done|nothing-actionable|blocked`, `boxes: <ids>`, `commits: <hashes>`.
- Open: `result: nothing-actionable` stalls the job after 1 run.
- Open: a token or run budget per job.

## Findings from the job 3g analysis (2026-12-16)

Source: `%LOCALAPPDATA%\away\logs\trimmed\report.claude-opus-5-5.md` (573 runs).
The items above are confirmed. These are new:

- Items with TASK-383..386 moved to `away-loop-guard` (approved 2026-12-16).
- **Report block fields compare as sets, not text.** Free-text reports had 0-58%
  word-set similarity (median 36%) between runs with the same content. Same `open` set,
  `commits: none` and `next` in {blocked, idle} for 2 runs is a stall: exact
  match, no threshold needed. This settles away-spec-gaps task 2.
- **Budget.** The job ran every 1-5 minutes for 19 h. Unchanged count plus no commit
  for 3 runs would have stopped it at 01:20 and saved ~16 h. D61 (count only) fires
  at 00:51; that also works.

## Script jobs

- Keep the script contract: print the status line; same output is evidence.
- Open: whether identical output stalls sooner than the count rule.

## Open questions

- How `away` learns the kind: a flag at `add`, or a variable in the Makefile.
- Who checks an agent's report block against git before trusting it.
