# Away harness: outside view and assessment (2026-12-16)

Question (Project Director): is the scheduler + make flow + prompts approach sound for
"agents pick up tasks while I'm away"? Should it be container-first instead of
tools-first? Sources: my own web search plus two opencode researchers with Tavily
(see "Opencode researchers" at the end).

## Verdict

- The core shape is the mainstream one. Keep it.
  - Fresh context per run, state in files and git, one task, test, commit.
  - That is the "Ralph loop" (Thoughtworks Radar: Assess, Apr 2026) and Anthropic's
    long-running harness (initializer + progress file + feature list + git).
  - Spec first (OpenSpec + Backlog) matches the Radar's prerequisites for
    "unattended overnight agentic builds" (Trial, Vol. 35, Nov 2026).
- The weak part is not the agent; it is where the guards live.
  - Your guards are in the prompt. Practitioners put them in the environment.
  - Quote (andrew.ooo): protections must be enforced by the environment, since
    "Nobody is watching at 3 a.m."
  - 3g evidence: 16.7 h idle loop, an unasked `v1.0.0` tag, a merge of another
    session's branch. All three were "forbidden" only in text.
- Container-first: no. Isolation-first: yes, and it is cheap.
  - The product is Windows-only (Task Scheduler, input hooks, GUI subsystem).
    A Linux container cannot test most of it; Windows containers are heavy.
  - A separate clone per away job gives most of the safety for near-zero cost.

## What others do (short)

| pattern | who | you |
|---|---|---|
| fresh-context loop, prompt file | Ralph loop, open-ralph-wiggum | yes (away tick) |
| progress file + task list + git log at start | Anthropic harness | yes, but large |
| task list as JSON, agent may only flip `passes` | Anthropic harness | markdown + grep |
| sandbox/VM per task | Docker Sandboxes, e2b, Codex cloud, Jules | no |
| container + worktree per agent | Dagger container-use | no |
| worktree per task, board/TUI | vibe-kanban, claude-squad, Conductor | partly (PR-*) |
| output is a branch/PR, human merges | Copilot agent, Codex, Jules, Devin | no: commits on main |
| cost cap per workflow, wall-clock cap | most guides | no (TASK-386 open) |
| no-progress detector | stop-condition write-ups | D61 + TASK-383 |
| verifiable done-condition | `/goal`, completion markers | report block `next:` |
| cross-model review between runs | goose, Radar | no (only in PM flow) |
| test the harness, not only the code | Thoughtworks Vol. 35 | trimmed-log analysis |

## Where the approach is strong

- Idle-triggered scheduling on a home PC is unusual and useful. Others use cron or
  cloud. Nothing found does "run when the user is away" locally.
- Spec-driven backlog with proposals: most loops run off one PROMPT.md and a TODO.
- You measure the harness (trimmed logs, similarity, simulation vs plan). The Radar
  calls this the missing piece: "test the harness".
- Local commits only, never push: a sane output boundary.

## Risks, most serious first

1. The agent edits the harness that runs it.
   - `away` is the product and the harness. release26 tasks (TASK-383/384/385) change
     `away-remaining`, `away-prompt.md` and the Makefile that drive the loop.
   - A bad commit can stop the loop, widen it, or remove a guard, with no one awake.
   - Fix: run the loop from a pinned copy (installed binary, a copy of the prompt and
     the make flow outside the work tree). The agent's changes take effect only when
     you install them. You already do this for `away.exe`; extend it to prompt/Make.
2. Shared working tree with other sessions.
   - The 3g agent merged `PR-sync-fast` and removed its worktree. Rules said no.
   - Fix: one clone per away job (`git clone --local`, not a worktree: worktrees share
     refs, so tags and branch deletes leak). It works on a `PR-away-<date>` branch.
     You fetch and merge what you like. Tags and merges in the clone harm nothing.
3. Stop and budget logic in prose.
   - The idle loop came from code (`away-remaining` counted a deferred task) disagreeing
     with the prompt (active milestone only). Weak models obey code, not prose.
   - Fix: the harness decides "nothing to do" before starting a model (your new
     `away-simulate.sh` skip is the right direction). Add a daily token or run cap in
     `away` itself (TASK-386), and stop after N runs without a new commit.
4. Context weight for weak models.
   - Each run reads CLAUDE.md (26 KB), progress.md (89 KB) and more; 3g made ~6,200
     refresh calls. Anthropic's harness keeps startup to progress file + list + log.
   - Fix: an `away-context.md` of ~2 KB written by the harness (active milestone,
     open boxes, last report, rules). CLAUDE.md stays for humans and the PM.
5. Markdown checkboxes as the task state.
   - Grep on `- [ ]` miscounted. Agents also reword markdown freely.
   - Fix: keep the markdown view, but let the harness own a small JSON/TSV state
     (id, status, blocked-reason) that the agent changes through one make target.
6. Same model writes, tests and judges its work.
   - Fix (later): a cheap second model reviews each away commit at the next run start
     and writes `review:` into the report block. Cross-model, as your PM flow does.
7. Host secrets in reach.
   - The agent runs as you: `~/.ssh`, git credentials, cloud tokens, MCP servers.
     Claude Code's sandbox does not cover native Windows commands.
   - Fix (cheap): a separate Windows user for away jobs, no credentials, repo clone
     only. Heavier: WSL2 for the Linux-testable packages.

## Container question, directly

- "Tools working first, container later" is fine here, with one change of order:
  isolation (own clone, own branch, pinned harness) before more features.
  - It removes the two worst incidents (tag, foreign merge) without new tooling.
- A container does not fix the idle loop, the counter bug or context bloat. Those are
  harness logic, and you need them in any wrapper.
- When to go container/VM: when you run untrusted dependencies, push from the agent,
  or run several agents in parallel. Then look at Docker Sandboxes or container-use.
- Do not wait for a "fully working system" before delegating. Delegate inside a box
  that makes mistakes cheap, and let the logs show what to fix next (you do this).

## Trajectory

- Good: each incident became a guard (D60, D61, TASK-383..386), and the guards are
  moving from prompt into code. Continue that direction.
- Watch: harness complexity (away + make + sync + refresh + simulate + plan + backlog
  + OpenSpec + ledgers). Each layer is another place for code and prose to disagree.
  Prefer deleting a layer to adding a prompt rule.
- Watch: the simulation step doubles model calls per run. Keep it only if the
  `sim-useful:` field says yes in most runs after a week.

## Suggested order

1. Pinned harness: prompt and make flow copied to the store at install time.
2. One clone per job, work on `PR-away-<date>`, PM merges.
3. TASK-383 (counter) and a run cap without progress, in `away`.
4. `away-context.md` small startup file.
5. TASK-386 token use, then a daily cap.
6. Cross-model review of the previous run's commits.
7. Separate Windows user; containers only when parallel or pushing.

## Sources

- Thoughtworks Radar, unattended overnight agentic builds (Trial, Nov 2026):
  https://www.thoughtworks.com/radar/techniques/unattended-overnight-agentic-builds
- Thoughtworks Radar, Ralph loop (Assess, Apr 2026):
  https://www.thoughtworks.com/en-de/radar/techniques/ralph-loop
- Anthropic, effective harnesses for long-running agents:
  https://anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Safest way to run coding agents overnight (Nov 2026, secondary):
  https://andrew.ooo/answers/safest-way-to-run-autonomous-coding-agents-unsupervised-overnight-2026/
- Background and cloud agents: https://flaviocopes.com/background-cloud-agents/
- Docker Sandboxes:
  https://www.docker.com/blog/docker-sandboxes-run-agents-in-yolo-mode-safely
- Dagger container-use: https://container-use.com/introduction
- Ralph loop from first principles: https://www.dreamhost.com/blog/ralph-wiggum/
- Stop conditions: https://dev.to/nesquikm/your-agents-run-forever-heres-how-i-make-mine-stop-4jp3
- Orchestrator comparison: https://nimbalyst.com/blog/best-agent-management-tools-2026/

## Opencode researchers

- MiMo V2.6 Flash (Tavily): finished before the stop. Full report:
  `research.2026-12-16.harness-research.mimo.md` (this folder).
- DeepSeek V4.1 Flash (Tavily): stopped after 16 calls, no report; its source list is
  appended to the MiMo file.
- Lesson: give research agents a call cap ("at most 5 searches, then write").

### What MiMo adds (agrees with the verdict above)

- Closest analog: `ableinc/coding-agent-loop`, a Go daemon.
  - Plan for approval, worktree, tests, draft PR; never merges.
  - Its rule: "The harness owns git and GitHub, not the agent."
- `agent-nightshift` refuses to start on a dirty tree; one issue per run, own branch.
- Deny rules over prose: "a deny rule stops the action when the model behaves badly;
  a line in AGENTS.md does not" (safeguard.sh).
  - Cheapest fix for the tag/merge incidents: opencode permission deny for
    `git tag*`, `git merge*`, `git push*`, `git branch -D*`, `git worktree remove*`.
- Guards must sit on the unattended path: one write-up had hooks that guarded the
  interactive session while the cron path bypassed them.
- Protect the scoreboard: the harness ticks `away-tasks.md` after it verifies a
  non-empty diff and green tests; the agent does not write the tick (reward hacking).
- No-progress breaker: same diff fingerprint and task id for 2-3 runs, then stop
  with a reason. Matches TASK-383 plus D61.
- MiMo calls the haiku simulation the least-evidenced part; budgets and breakers are
  the well-evidenced ones. Same as "Watch" above: judge it by `sim-useful:`.
- Container view: worktree + permissions first; containers when unsupervised. On
  Windows the friction is high; one solo-dev note keeps containers "designed in, not
  shipped". Containment and authority are separate policies.
- Landscape: Jules shuts down 2026-12-31; vibe-kanban community-maintained;
  container-use active but pre-1.0; OpenHands active; SWE-agent slowing.
