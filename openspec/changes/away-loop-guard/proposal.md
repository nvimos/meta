# away-loop-guard: stop idle resume runs and make runs comparable

Tags: away, loop, resume
Status: Approved (Project Director, 2026-12-16). Milestone release26.
Tasks: TASK-383 to TASK-386 (project:away, milestone release26).

## Why

- Job 3g ran 573 times. 535 runs (15.5 h) were idle after the milestone work
  ended at 02:25 UTC on 2026-12-16.
- Root cause: `make away-remaining` counts boxes the resume prompt forbids
  (TASK-344, Q1 2027). The count stayed at 1 with nothing allowed to do.
- The prompt had no "nothing to do" rule, so every idle run re-checked the tree,
  reran tests and wrote a new report with the same facts.
- Stall detection needed identical output (D38). Reports never matched: 0
  exact duplicates in 573 runs; word-set similarity 0-58%, median 36%.
- Evidence: `C:\Users\jazzo\AppData\Local\away\logs\trimmed\report.claude-opus-5-5.md`.
- Context: `away-resume-kinds` (findings), `away-spec-gaps` (its task 2 moved
  here), D61 (3 stall ticks, in code as `43f23ff`, TASK-376).

## Decided formats

- Blocked box: append ` (blocked: <reason>)` to the box's first line in
  `away-tasks.md`.
- `away-remaining` (TASK-383) skips blocked boxes and boxes whose backlog
  milestone is later than the active milestone.
- Report block, written to `doc-wip/away-last-run.md` and printed at the end
  of every run:

  ```
  away-report:
    head: <git log -1 hash after your commits>
    done: <task ids, or none>
    commits: <hashes, or none>
    open: <task ids of unticked boxes>
    blocked: <task id: reason, one per id, or none>
    next: work | blocked | idle
  ```

- Stall on the block: same `open`, `commits: none`, and `next` in
  {blocked, idle} for 2 runs in a row. Fields compare as sets, not text.

## Task 383: away-remaining skips blocked boxes

- Evidence: the count stayed 1 with only TASK-344 open. Milestone work ended
  at 23:44 on 12-15; the count reached 1 and the job kept running to 02:25.
- Change: `away-remaining` skips `(blocked: ...)` boxes and boxes whose
  milestone is after the active one. With only TASK-344 open it prints
  `remaining work = no [count=0]`.

## Task 384: resume prompt stop rules and report block

- Evidence: 535 idle runs made 396 test/vet runs and about 5,900 refresh calls
  on an unchanged `main`. Each run wrote the same report.
- Done in this change: `away-prompt.md` (rewritten 2026-12-16) now has:
  - a cheap start check: `away-last-run.md`, `make away-remaining`,
    `git log -1`; stop if HEAD and `next` match the last report;
  - the blocked marker and "do not ask the question again";
  - "never act on your own open question" (the agent tagged `v1.0.0` 90 min
    after asking, with no answer);
  - no commits, merges or removals in another session's lanes or worktrees
    (at 17:00 the agent merged `PR-sync-fast`, an uncommitted lane);
  - the PowerShell note: check flags with `--help`; bash syntax failed about
    40 distinct times;
  - tests only when something changed;
  - the report block above.
- Open: stalling on the block (TASK-384 AC #7) needs the Project Director to
  choose warn or stall. Until then the stall rule above is not enforced.

## Task 385: away-refresh takes only away-* changes

- Evidence: at 10:47 on 12-16, `make away-refresh` appended 34 proposals from
  other projects (`ops-*`, `purrage-*`, `zen-*`) to `away-tasks.md`. The agent
  reverted it with `git checkout`.
- Change: `tool/away-refresh.sh` reads only openspec changes named `away-*`,
  and does not add a box that is already in `away-tasks.md`, ticked or not.

## Task 386: record agent token use and cost per run

- Evidence: the 573 runs have no token or cost figures, so a loop's cost cannot
  be measured.
- Change: each agent run log ends with tokens in/out and cost when known.
  `away runs` or `away info` shows the total per job.
- Open: the source (opencode run output or stats, or the resume target printing
  a line). TASK-386 AC #1 decides.

## Not in this change

- Script jobs keep the count rule (`away-resume-kinds`, "Script jobs").
- Token budget per job: open in `away-resume-kinds`; depends on TASK-386.
- How `away` learns a job's kind: open in `away-resume-kinds`.
