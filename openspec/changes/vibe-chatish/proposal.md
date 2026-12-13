# vibe-chatish: one prompt in, one answer out, from whichever agent may run

Status: To Do (backlog TASK-324). Not approved, nothing built.

## Why

`vibe -p` stops with `billing_vibe_budget_exhausted`, and `make away-resume` hides the failure
(`|| true`), so away keeps retrying. Work should carry on with an agent that is allowed to run.

## What I do and see

`vibe-chat "fix the failing test"` (or `-p "…"`, or the prompt on standard input). It runs an
agent, prints the answer and returns. If `vibe` is out of budget it says so on standard error and
uses the next agent. If none can run, it says why and exits non-zero.

## Scope

In:
- a throwaway Go program in `~/ws/vibe-chatish`, existing packages allowed
- prompt from an argument, `-p` or standard input
- an ordered list of agents, each run through its own headless command (`vibe -p`, `opencode run`)
- quota and billing errors recognised per agent; only those move on to the next one
- a `CLAUDE.md` there pointing to `nvimos-away-team/CLAUDE.md` for how to build (implement, test,
  review, separate verifier), with state and records kept in the new folder

Out:
- driving `vibe`'s interactive chat to get past its budget. It was the original idea; Claude Code
  declined it, because it works around a usage limit.
- extra accounts, key switching, or anything else that avoids a provider's limit
- maintenance beyond making it work

## Impact

`nvimos-away-team/Makefile`: `away-resume` could call `vibe-chat`, and stop hiding failures.
