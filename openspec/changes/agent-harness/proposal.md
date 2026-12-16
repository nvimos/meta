# agent-harness: a tool of its own that runs tasks through fixed steps

Tags: harness, agents, away
Status: To Do (backlog TASK-319). Name: `nvimos-first-officer`. Background:
`doc-wip/readme.2026-12-13.ops-as-agent-harness.md`.
Review: nvimos-away-team `.prompts/2026-12-13-1408-agentreview-muse-agent-harness.md`
(fresh muse-ember review, VERDICT: revise first; its blockers are folded in
below, owner calls marked OPEN-DISAGREEMENT).

## Why

Delegating work today means hand-written prompts, rules retyped each time and coordination kept in
files by the agents themselves. A harness reduces that to the same recorded steps every time. (Not
a determinism promise: what is guaranteed is record completeness — every invocation's prompt,
answer and verdict is written — not identical behaviour.)

## Decided (user, 2026-12-13)

- The harness has its own repository, named with the `nvimos-` prefix like the others.
- **The harness and the runner are separate. away is the runner:** it executes tasks, survives the
  app closing, keeps logs, enforces limits and stops runs. It stays make-only and knows nothing of
  roles, models or steps. The harness composes context, picks runners from the roster, runs the
  steps and keeps the prompt record.
- The steps are fixed: build, review, fix, verify
- Iteration is by signal, not by loop. One signal runs build, review, fix once and stops. To go
  again, the user signals a new iteration of the same task. There is no automatic repeat, because
  runaway loops are a known hazard.

## What follows from that

### Signal and iteration safety (against away's tick-and-reprobe behaviour)

- One away job per iteration. The harness submits a new job only on an explicit user signal; a
  signal is the user's confirmation of the composed draft (the background doc's human gate:
  nothing starts before it).
- A signal while an iteration is running is rejected (not queued).
- The harness keeps a persisted iteration state file next to the run file:
  `pending → claimed → running → done / failed`. The target's make entry claims it atomically
  before step 1. Re-entry (a second tick of the same job, e.g. after a crash or cap-kill) that
  finds a stale or running claim marks the iteration `failed-abandoned`, prints `remaining=no`,
  and resumes nothing. Unknown state fails closed.
- The real make run does one iteration and then prints `remaining=no`, so away does not start it
  again. The `DRY=1` probe is side-effect-free and consumes no signal.

### Step semantics

- Entry/exit per step. Failure = the step's process exits nonzero or its required artifact is
  missing. A review verdict with blockers is *not* a step failure: it is the expected input to
  fix. Builder nonzero exit or failing tests stop the iteration; review never runs.
- Review-pass skips fix. Fix requires passing tests to exit successfully.
- The last mutation is never re-reviewed inside the iteration — by design; the next signal's
  review step re-reviews the accumulated diff.
- Verdicts are machine-readable (a small pass/blockers list file), so fix and the next iteration
  consume structured input, not prose.
- Reviewer must be a different model family than the builder (the away-team rule).

### Worktree and commit ownership

- The harness creates the worktree/branch per task; the builder and fixer commit their own work;
  the reviewer is read-only; the harness never merges.
- Entry condition for each step: the worktree is clean, or the leftover dirty state from a
  crashed earlier iteration is reported to the user before anything runs.

### Records

- Each iteration keeps its own prompts, answers and verdict; the next one gets the previous
  verdict (machine-readable) as context. Record format: the away repo's `.prompts/` header fields
  (role, model, job id, start/end, exit, verdict).
- Record completeness on crash: the prompt is written before the agent is invoked; if the harness
  dies mid-step, a stub is appended so the record shows the invocation started and ended unknown.

### Task-level done

- The run file carries a task-level done-when; a max-iteration budget guard stops the user from
  signalling forever (harness warns and requires an explicit override to continue).

## Prerequisites (entry criteria for the integration milestone)

- away run logs (TASK-316 / away-run-logs) and graceful stop (TASK-317 / away-terminate) must be
  merged before the harness's away integration is built. Unit work against a fake runner does not
  wait for them.

## v1 scope boundary

- v1 is CLI-only. Ops compose/status (and an "Agents" log tab) is a follow-up change, not in this
  one.
- Context composition is bounded: per role, v1 sources are the task/proposal from the planning
  repo, the target repo's rules files, and the previous verdict. Nothing unbounded.

## Run file (minimal schema)

Lives in the harness repo; builders may not edit it (reviewer and harness hold the truth).

- task id, goal, task-level done-when
- target repo, branch/worktree, base commit
- per-step runner pins (build/review/fix), limits (cap, max-iterations)
- context sources per role
- iteration list with state per iteration

## Roster

- Source of truth: the away repo's `roster.md`, referenced (not copied). Gains an invocation-seam
  column per CLI (`vibe -p` + `VIBE_CWD` vs `opencode run -m provider/model`), per-role
  eligibility, and a fallback default per role.

## Per-run cap (user, 2026-12-13; TASK-326)

away's default per-run cap is 45 minutes (OP, 2026-12-14; D57 — the 3h value from 2026-12-13 was temporary; before that it was 20 minutes), for every job. Agent lanes pass their own per-task timeout at add time when they need more (TASK-317-era ruling: a job's stored timeout overrides the global default on every start). An initial setting, to be refined.

## OPEN-DISAGREEMENT

- Quota-dead runner: fail the iteration, or substitute another roster member before any work?
  (roster.md has 24h retry rules. Owner call.)

## Direction (Project Director, 2026-12-16)

Tasks: TASK-391 to TASK-393. States: `harness-state-machine` (TASK-388..390).

- The harness is the broader nvimos direction. Away is not the harness.
  - Away today: an executor that runs the building step on a trigger.
  - Maybe later: away runs other steps too, as another instance. Not decided.
  - Open, not decided: away limited to scheduling. Windows Task Scheduler;
    Linux systemd, cron or `atd`; macOS cron or launchd. Away starts a job and
    delegates; it instructs agents only through prompts.
  - The harness task states (`harness-state-machine`) are not away's jobs or
    run states.
- Discussion and spec only for now; nothing to build yet.
- The harness is mechanical, not LLM based. It may launch or ask agents at
  some points; its own decisions are code.
- Automated from approved proposal to merge, where the instance allows it.
- Instance profiles (TASK-391): one harness, several instances.
  - Strict (production): human gates, no auto-merge.
  - Loose: approve and accept by a trusted agent, auto-merge.
  - Approve and accept actors are configuration, never hard-coded. "Project
    Director" is only an example; it can be a trusted agent.
- Merging by hand is not a goal: a report to read beats clicking "merge".
  - Supersedes "the harness never merges" (Worktree and commit ownership) for
    instances that allow auto-merge; strict instances keep it.
- Rules live in the harness, not in project text files (TASK-392). Today they
  are mixed into CLAUDE.md, `away-prompt.md` and make targets.
- Agent tools are separate from the Project Director's tools: restrictions
  attach to the agent run, not the shared user configs (TASK-387).
- Git isolation (TASK-393) is configuration, three options, each with a use
  depending on taste and project type:
  1. one repo: agents work in the main checkout.
  2. worktrees, each agent worktree with its own hooks
     (`extensions.worktreeConfig`, per-worktree `core.hooksPath`).
  3. clone per job (full ref isolation; more I/O on big repos).
- Where the state lives is undecided on purpose.
- Inside vs outside, not human vs agent (Project Director, 2026-12-16):
  - An agent running inside a harness instance never changes that harness
    (config, gates, limits, rules), so runs stay predictable.
  - Any actor outside the instance, human or agent, may be directed to change it.
  - Edge: a harness working on its own source edits only its worktree; the
    running instance changes when an outside actor installs it.
- Reports instead of clicks: per task, a digest per period, or both; set per
  instance (Project Director, 2026-12-16).
- Outside view: `away-loop-guard/research.2026-12-16.harness-assessment.md`.

## Later, not now

Extra steps, suggested by an agent or found necessary, possibly approved per task.

## Name (user, 2026-12-13)

`nvimos-first-officer`: in Star Trek the first officer assembles the away team, hands out the roles
and reports back.

## Acceptance tests (named now, fake agents + fake make)

DRY-probe writes nothing; duplicate signal rejected; crash-between-steps re-entry marks
failed-abandoned and runs nothing; cap-kill leaves no auto-retry; quota failure at pick time
follows the ruled policy; review-pass skips fix; builder nonzero exit means review never runs;
fix requires passing tests.

## Agent availability log (user, 2026-12-13; TASK-325)

Every suspend, resume and test call of an agent is recorded (time, agent, limit window, retry
time, error), so response rates and reset windows can be measured. Kept by hand in
`nvimos-away-team/roster-events.tsv` until the harness writes it.
