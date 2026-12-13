# agent-harness: a tool of its own that runs tasks through fixed steps

Tags: harness, agents, away
Status: To Do (backlog TASK-319). Name open (see below). Background:
`doc-wip/readme.2026-12-13.ops-as-agent-harness.md`.

## Why

Delegating work today means hand-written prompts, rules retyped each time and coordination kept in
files by the agents themselves. A harness does that the same way every time.

## Decided (user, 2026-12-13)

- The harness has its own repository, named with the `nvimos-` prefix like the others.
- **The harness and the runner are separate. away is the runner:** it executes tasks, survives the
  app closing, keeps logs, enforces limits and stops runs. It stays make-only and knows nothing of
  roles, models or steps. The harness composes context, picks runners from the roster, runs the
  steps and keeps the prompt record.
- The steps are fixed: build, review, fix.
- Iteration is by signal, not by loop. One signal runs build, review, fix once and stops. To go
  again, the user signals a new iteration of the same task. There is no automatic repeat, because
  runaway loops are a known hazard.

## What follows from that

- Each iteration is numbered and keeps its own prompts, answers and verdict; the next one gets the
  previous verdict as context.
- A finished iteration reports no remaining work to away, so away does not start it again. Its
  stall and timeout limits stay as a second guard.
- A failed step stops the iteration; nothing retries on its own.

## Later, not now

Extra steps, suggested by an agent or found necessary, possibly approved per task.

## Name (open)

Candidates: `nvimos-foreman` (suggested: hands out work and checks it), `nvimos-crew` (fits "away
team"), `nvimos-conductor`.

## Open

Run file format, roster format, how Ops starts a run and reads its status.
