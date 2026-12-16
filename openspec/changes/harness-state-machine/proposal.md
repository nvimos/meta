# harness-state-machine: task states for a mechanical harness

Tags: harness, agents, states
Status: Open proposal, discussion only (Project Director, 2026-12-16). Not approved.
Nothing to build yet.
Milestone: harness
Milestone-Id: m-1
Tasks: TASK-388 to TASK-390, TASK-394.
Related: `agent-harness` (TASK-319), `auto-merge`, `kanban-board-mode` (separate).

## Scope

- Abstract: which states a task has, which fields, which transitions. Not tied
  to any existing tool.
- Away is not the harness. Away is today an executor: it runs the building step
  on a trigger. It may later run other steps as another instance; not decided.
- Away's jobs, ticks and run state are not these states.

## Why

- A task has more stages than open and done: building, testing, reviews,
  verification, acceptance. Today nothing records where a task is.
- A mechanical harness needs a state per task to decide what happens next.

## States (draft)

Tense rule: `-ing` = an agent or the harness acts next; past participle = the
task waits at a gate.

- proposed, approved, building, testing, reviewing, verifying, implemented,
  accepted, merged.
- `merged` is its own state after `accepted`, so a failed merge (conflict, red
  tests after rebase) is visible. Decided (Project Director, 2026-12-16).
- Only tasks have states; a proposal's state is derived from its tasks. Leaning,
  not firm; may change (Project Director, 2026-12-16).
- `building` covers rework.
- `skipped`: terminal, with a reason. Reasons to start: `rejected`, `dropped`.
- `blocked`: a flag on any state, with a reason. On unblock the task returns
  to the same state (as a state, that position would be lost). Decided
  (Project Director, 2026-12-16).

## Transitions are configuration

- The order of steps is not fixed. Examples a configuration must allow:
  - build, review, test, review.
  - several review rounds between any two steps.
  - test before or after review.
- The state machine is flexible enough to express these; the order is a
  per-instance setting, not code.
- Checks guard transitions, e.g. leaving `building` needs a real diff; leaving
  `testing` needs green tests. Exact checks and order: configuration.

## Who moves a task

- No actor is hard-coded, for any state or gate.
- Reviewer and verifier: a different model family than the builder by default;
  configuration may override (Project Director, 2026-12-16).
- A verifying agent may update the state, after it ran the tests as a user
  would (interactive tests, as built in Ops). It may then mark the OpenSpec
  proposal and the Backlog.md task. A human can do it; it does not have to be one.
- Approve and accept gates: a human, a trusted agent, or automatic, per
  instance.

## Limits

- Effort, cost and time are limited: per task, per state, per run (form open).
- Example: after N attempts in `building`, the task gets the `blocked` flag.
- A limit reached sets the `blocked` flag; the task does not just wait or die.
  Decided (Project Director, 2026-12-16).
- Graceful wrap-up (TASK-394): near a limit (e.g. 3% left) the harness signals
  the agent to wrap up and save its progress, so hours of work and tokens are
  not thrown away. Must work.
  - Channel: a file the agent is told to check from time to time (simplest).
    Socket or pipe: later. Agent CLI hooks may deliver it without polling:
    later option.
- No limit on the number of tasks per state.

## Not in this change

- A board view: separate project (`kanban-board-mode`); neither dictates the
  other.
- Implementation, storage location, file format: later.
