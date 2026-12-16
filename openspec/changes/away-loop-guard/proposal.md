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

## Task 387: separate the Project Director's tools from the agents' tools

- Evidence: in job 3g the agent tagged `v1.0.0` and merged another session's
  `PR-sync-fast`. The prompt forbade both; prose does not hold at night.
- The usual fix is deny rules in the agent CLI (opencode permissions, Claude
  settings, git hooks). Here the Project Director and the away agents share one
  Windows user and one set of configs:
  - `~/.config/opencode/opencode.jsonc`, `~/.claude/settings.json`, git config and
    hooks, MCP servers, credentials.
  - A deny rule there would also restrict the Project Director's own sessions.
    That is not wanted: interactive tools stay unrestricted.
- Principle (Project Director, 2026-12-16): restrictions attach to the agent run,
  not to the user or the machine. The harness chooses the restricted profile when
  it starts an agent; nothing the Project Director starts by hand gets it.
- Agent profile, first cut:
  - allowed: edit files in its work tree, run tests, `git add`, `git commit` on its
    own branch.
  - denied: `git tag`, `git merge`, `git push`, `git branch -D`, `git worktree
    remove`, `git stash drop`, edits outside its work tree, edits to the harness
    files (prompt, Makefile resume targets, `tool/away-*`).
- Options, cheapest first (AC #1 decides; combine as needed):
  1. A named opencode agent: `opencode run --agent away ...` with a permission
     block for that agent only. The default agent keeps full rights. Same config
     file, so an edit to it affects both: deny the agent edits to that file.
  2. A separate config file for agent runs: the resume target points opencode at
     it (`OPENCODE_CONFIG`, per opencode docs; verify) and passes `--settings` /
     `--disallowedTools` to `claude -p`. `tool/away-simulate.sh` already does the
     Claude half: its tool limits are on the command line, not in user settings.
  3. Git level: one clone per away job (not a worktree: worktrees share refs, so
     tags and branch deletes leak) with its own hooks, e.g. a
     `reference-transaction` hook that refuses tags and refs outside `PR-away-*`.
     The Project Director's checkout has no such hook.
  4. A separate Windows user for away jobs: own profile, own configs, no
     credentials. Strongest; most setup.
- Recommendation: 1 or 2 for the CLI, plus 3 for git. 4 later, if agents get
  credentials or network writes.

## Outside view (2026-12-16)

Full report: [research.2026-12-16.harness-assessment.md](research.2026-12-16.harness-assessment.md)
(web search by the PM, plus MiMo V2.6 Flash with Tavily:
[research.2026-12-16.harness-research.mimo.md](research.2026-12-16.harness-research.mimo.md)).

- Verdict: the core shape is sound and mainstream.
  - Fresh context per run, state in files and git, one task, test, commit: the
    Ralph loop and Anthropic's long-running harness.
  - Weak spot: the guards are in the prompt, not the environment. The idle loop,
    the `v1.0.0` tag and the foreign merge all broke prose-only rules.
  - Isolation first, containers later: most of `away` is Windows-only.
- Already matches others: fresh-context loop, progress files, no-progress stop
  (D61, Task 383), measuring the harness itself.
- Missing compared with others: sandbox per task, branch/PR as output, cost cap,
  machine-owned task state, cross-model review.
- Strong points: idle-triggered local runs (rare), proposal-backed backlog,
  harness measurement (trimmed logs, simulation vs plan).
- Risks, most serious first:
  1. The agent edits the harness that runs it: run from a pinned copy that changes
     only on install.
  2. Shared tree with other sessions: one clone per job on `PR-away-<date>`.
  3. Stop and budget rules in prose: put them in code (skip check, run cap, Task 386).
  4. Heavy startup context for weak models: a ~2 KB startup file.
  5. Markdown checkboxes miscount: the harness owns task state and ticks.
  6. One model writes, tests and judges: add cross-model review.
  7. Secrets in reach: separate Windows user later; tool split now (Task 387).
- Containers fix none of the idle loop, counter bug or context weight; use them
  for parallel agents, pushing or untrusted dependencies.
- Trajectory: good (incidents become guards, guards move into code). Watch layer
  count; keep the haiku simulation only if `sim-useful:` says yes over a week.
- Suggested order: pinned harness; clone and branch per job; Task 383 and a run
  cap; small startup file; Task 386 and a token cap; cross-model review; separate
  user.
- First run with simulation (20261216T210420Z): TASK-377 done in ~8 min, rules
  followed; `sim-useful: partly` (task choice matched; it lacked git state and
  over-asked a settled question). The agent asked the prompt to state main vs PR
  branch: CLAUDE.md's claim rule conflicts with the away-resume practice.

## Not in this change

- Script jobs keep the count rule (`away-resume-kinds`, "Script jobs").
- Token budget per job: open in `away-resume-kinds`; depends on TASK-386.
- How `away` learns a job's kind: open in `away-resume-kinds`.
