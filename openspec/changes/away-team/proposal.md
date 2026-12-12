# Away Team: a probe-admitted, stall-guarded Windows job queue

Tags: away, go, windows, cli, agents, jobs
Status: To Do (backlog TASK-312)
Started by: DeepSeek V4.1, 2026-12-12

## Why

Long Makefile jobs (webp conversion, batch asset work) need the machine to sit idle for hours, and no
scheduler understands "run this only while I am away, stop when I come back, and don't spin forever on
a target that stopped making progress". `at`/`batch` cannot probe whether there is work left, cannot
stop on real input, and do not know about battery or sleep.

**Away Team** (`away.exe`, Go, Windows 11) is a job queue in the spirit of `at`/`batch` with two
additions: admission by probe and a stall guard. It never knows what a job does; it knows only the
probe contract and the run contract.

The full specification is the project's `away-spec.md`. This change records the decisions taken on the
spec's open questions and the way the build is split between agents.

## What Changes

- New Go CLI `away.exe`: `add`, `list`, `status`, `enable`, `disable`, `cancel`, `resume`, `prune`,
  `tick-all`.
- Admission by probe: `make <target> <vars> DRY=1` must print `remaining work = yes|no`; a probe that
  says `no`, errors, times out or changes files is rejected.
- Store `%LOCALAPPDATA%\away\jobs.json` with atomic writes and cross-process locks.
- Unattended runs only when the machine is idle for 10 minutes, on AC or above the battery floor, and
  the user has no activity run in progress (5-minute grace on real input).
- Stall guard: a job that does not reduce its remaining count for 3 completed runs becomes `stalled`.
- One Windows scheduled task `away-tick`, created by `away enable`.
- `--ui` jobs: one at a time behind `ui.lock`, killed as a process tree.

## Decisions (2026-12-12)

These close the spec's **OPEN** items. The spec wins where this list is silent.

- Make environment: **Git Bash / MSYS2 GNU make on PATH**; `make` is invoked directly, recipes are
  POSIX-shell compatible. WSL out of scope.
- `mo` = **30 days** fixed; `y` = 365 days.
- Activity-run gap = **60 seconds**; stop grace = **5 minutes**.
- Injected input: keyboard `LLKHF_INJECTED` (0x10) or `LLKHF_LOWER_IL_INJECTED` (0x02); mouse
  `LLMHF_INJECTED` (0x01) or `LLMHF_LOWER_IL_INJECTED` (0x02).
- Probe output-modification check: **included as a tripwire** — directory mtimes plus file count,
  `.git` included, OS/sync artefacts excluded; out-of-tree writes are documented as invisible.
- `--max-run`: **included** as an `add` flag; default 20m; `0` means no cap.
- Prune default: **30 days**, terminal states only (`done`/`failed`/`cancelled`/`rejected`), age from
  the terminal state, `--dry-run` preview.
- Long path: **warn, do not reject** (spec amendment; owner confirms at go).
- One run at a time in v1; `ui.lock` serializes UI jobs only.

The reviews also forced: the status line gains an optional `count=N` on every run so the stall guard
has a source; `jobs.lock` is held only around state mutations (per-job lock guards a run); the
scheduled task is written as XML (logon + periodic repeat, wake/hidden/battery flags); the machine is
held awake during a run; `PATH` and the resolved `make.exe` are captured at `add` and sub-make flags
are stripped; runs are killed through a Windows Job Object with a `taskkill /T` fallback; the store
keeps a schema version and a last-good backup; and UI jobs plus input hooks are spike-gated, to be
deferred to v1.1 if the spike fails. All are recorded in the project's `progress.md`.

Path management (binding): internal state and `jobs.json` store absolute **Windows** paths; identity
is case-folded; input accepts Windows, UNC and MSYS `/c/...`; terminal reports use **forward slashes**;
Task Scheduler and OS calls use native backslashes; all conversions live in `internal/pathutil`.

## The build split

Five lanes behind a frozen shared contract, one worktree and branch per lane, merged by the PM in
order: foundation → execution → CLI → scheduler → power/input. The full brief, ownership table and
merge order are in the project's `initial-prompt.md` and `agent-swarm.md`.

Reviews of the brief were commissioned from three free models. Their findings (stall-count source,
lock scope, task XML, sleep prevention, battery hysteresis, environment capture, Job Objects, deferring
UI jobs) are folded into the brief before implementation starts. The board keeps the open decisions.

## Impact

- new repository `nvimos-away-team`: Go module, `cmd/away`, `internal/{job,pathutil,makefile,store,proc,probe,runner,cli,sched,power,input}`.
- no change to Ops, relay or the nvim config.
- this planning repo: this change and TASK-312.

## Open questions

- Does the status line gain `count=N` (DeepSeek/Muse/Gemini all flag `last_count` having no source),
  or does the stall guard drop the count and use three consecutive completed `remaining work=yes` runs?
- Is `--ui` part of v1, or deferred to v1.1 until a hook/sleep spike has passed?
- Long path: reject (spec) or warn (Mistral/Gemini)?

## References

- `away-spec.md` in `nvimos-away-team`.
- Spec feedback: `away-spec.gemini-3-flash-preview#google.md`, `away-spec.mistral.md`,
  `away-spec.deepseek-v4.1-flash-free#opencode.md` (now dated in `nvimos-away-team/.archive/`).
- Brief reviews: `initial-prompts.deepseek-v4.1-flash-free.md`,
  `initial-prompts.gemini-flash-latest.md`, `initial-prompts.muse-ember-1.1-free.md`,
  `initial-prompt.gemini-3-flash-preview#google.md` (now dated in `.archive/`), plus the
  `*.claude-sonnet-5-5#anthropic.2026-12-12_1056.md` record reviews.
- Coordination lessons: `nvimos-ops/doc-wip/readme.2026-11-19.agent-collaboration.md`; the board is
  `nvimos-away-team/agent-swarm.md` and the progress record is `nvimos-away-team/progress.md`.
