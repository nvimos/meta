# away-loop-guard tasks

Status: approved (Project Director, 2026-12-16). Each item is a Backlog.md task
(project:away, milestone release26).
Do not tick a box until the code is tested and committed.

- [x] 1. Away-remaining skips blocked and later-milestone boxes. TASK-383
  Done when: a box marked `(blocked: ...)` is not counted; with only TASK-344
  open, `make away-remaining` prints `remaining work = no [count=0]`; a test
  uses a temp `away-tasks.md`.

- [ ] 2. Resume prompt stop rules and fixed report block. TASK-384
  Done when: `away-prompt.md` has the stop rules and the report block (done in
  this change, see proposal "Task 384"); the stall on the block is built, and
  the warn-or-stall choice is recorded (AC #7).

- [ ] 3. Away-refresh takes only away-* changes. TASK-385
  Done when: a non-away change in openspec adds 0 lines to `away-tasks.md` on
  a temp copy; an already-listed away box is not added again.

- [ ] 4. Record agent token use and cost per run. TASK-386
  Done when: the source is decided (AC #1); each agent run log ends with
  tokens and cost when known; `away runs` or `away info` shows the job total.

- [ ] 5. Separate the Project Director's tools from the agents' tools. TASK-387
  Done when: the option is chosen (AC #1); an away agent run cannot tag, merge,
  push or delete branches (shown by a test run on a temp clone); the Project
  Director's own opencode/claude/git sessions are unchanged.
