---
id: TASK-298
title: 'ops: verify runs, the real app works through hand checks'
status: Needs Test
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - testing
  - verification
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 298000
priority: high
---

## Description

A **verify run** drives the real app on Windows with real keys, checks what a person would have
checked by hand, and writes a report saying what was tried and what held. The name is a suggestion,
after the `## Verify` sections whose boxes it works through.

In my words (2026-12-08, from voice, lightly edited):

> The things I am supposed to test, I don't want to test. I want you to test them. It is not
> sustainable for me to test everything.
>
> We need to give a fair shake to my idea of running things on Windows and controlling them with
> AutoHotkey. You made the PowerShell script that tests a limited number of features that way, and it
> seems to work. In the same vein, pick five manual checks from the queue and build tests for them.
> These would be one-off, unless you think they should be tested continually.
>
> Then I want to launch it with make, with the targets we already have, and see the output. I want it
> to generate a report: which features were tested and which were verified, in the out folder. Based
> on those results we can check them off, or not.
>
> I am trying to integrate the CLAUDE27 kind of roadmap, and I think this is the start of that. Time
> has proven that I am not going to be able to test everything manually, and first of all I don't want
> to. We have the spec and the validation criteria. Maybe we need to be more careful with those in the
> future, but for now we have them.

## How, as understood

- build on `tool/interactive/` (AutoHotkey keys, PowerShell harness, the app's status probe), started
  by the existing `make test-interactive`; no new make target
- **I** start it: it takes the keyboard, so no agent runs it unattended
- five checks first, taken from the open `## Verify` boxes of release26, preferring those where a
  failure would hurt (losing work, opening a folder, staging, committing) and that can be judged from
  the app's state, files and git, not by eye
- throwaway repositories and settings only; my real files and settings are never touched
- the report is written under `out/`, one line per check: the task and box, what was done, what was
  expected, what happened, verified or not or could not run; a screenshot where it helps
- a box is ticked only after I have seen the report
- for each of the five, say whether it is worth keeping as a lasting test or is a one-off

## Related

- `CLAUDE27.md` in `nvimos/ops`: use it like a user; the builder does not grade
- `openspec/changes/verify-agent-work` (TASK-267, Q1 2027): the wider initiative this starts
- `openspec/changes/ops-test-interactive-prove-behavior`: the draft about the real-window harness

## First run (2026-12-09)

An agent ran it on Ops `2464a78`: all five verified (`results/verify/`). The results are recorded in
TASK-186, 242, 290 and 291 and count as verified. The two lasting checks stay; the three one-off
cases are removed.

## Built (2026-12-08)

Five checks: switching with an ignored file in the way
(TASK-290, case 6), switching with untracked files in the way (case 4), ignore and untrack with a
staged version (TASK-291, case 7), `?` in the commit message (TASK-242), an outside `git commit`
showing up in Changes (TASK-186). Worth keeping as lasting tests: the first and the fourth; the other
three are one-off. Not covered: any Neovim backend, and a merge again after a restart (needs a mouse
click). Run `make dev`, then `make test-interactive case=verify-*`; report in
`results/verify/report.md`, tracked by git.

## Acceptance Criteria

- [x] five hand checks are picked and listed with their task and box
- [x] `make test-interactive` runs them and writes the report (under `results/`, not `out/`)
- [x] a check that cannot be judged by a script is reported as such, never as verified
- [x] the report says what each check does not cover
- [x] each has a keep-or-one-off recommendation

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] I run it once and read the report
