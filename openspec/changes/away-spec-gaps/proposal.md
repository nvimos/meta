# away-spec-gaps: close the gap between the spec and the code

Tags: away, spec, audit
Status: Approved (Project Director, 2026-12-16). Milestone release26; `make away-sync`
adds the open tasks to away-tasks.md.
Tasks: TASK-376 (first), TASK-377 to TASK-382 (project:away, milestone release26).

## Why

- A read-only audit on 2026-12-16 compared `away-spec.md`, `progress.md` decisions
  and the approved proposals with the Go code.
- Six spec requirements are not built, or are built only in tests.
- Some proposals say "Built" while their requirements are missing.
- Spec text still describes the removed DRY=1 probe.
- Acceptance for each proposal must check the code, not its status line.

## Loop prevention (first priority, Project Director, 2026-12-16)

- An unchanged count of remaining tasks is a reason to stop a job: it is a
  potentially runaway loop that burns tokens.
- The first spec was right: stall after 3 ticks without a lower count.
- D38, which replaced it with identical-output hashing, was a mistake.
- D61 restores the rule (spec sec 6). Code: TASK-376, moved into this change
  as task 1. Done: committed as `43f23ff`.
- Very similar output is a strong signal that a loop is about to form.
  - How it works in practice is open: what a resume job prints, how and where
    is not firmly defined. See `away-resume-kinds`.
  - On raw output, the last 30 run endings of job 3g were 38% similar on
    average (23% to 57%), so raw text comparison alone would not have fired.
    A fixed report block would make runs comparable.
  - Update 2026-12-16 (3g analysis, 573 runs): final reports were 0-58% word-set
    similar (median 36%) between runs with the same content; 0 exact duplicates. Text
    similarity is dropped; see `away-resume-kinds` "Findings" (TASK-383..386).
  - Also found: 8 away backlog tasks (TASK-316, 320, 323, 327-331) are still
    "Needs Test" although their `away-tasks.md` boxes are ticked. The resume
    agent reported this in many runs and left it.

## Gaps (verified 2026-12-16 in the away repo)

Each gap names the evidence and how sure the check is. "Sure" means the
absence was confirmed by grep over non-test Go files.

1. Stay-awake during runs is missing (spec sec 7.4, D6). Sure: high.
   - `away-spec.md:337-339` requires `SetThreadExecutionState` per run.
   - `progress.md:99` (D6) accepts it.
   - Only `tool/probe/sleep/sleep_windows.go:25,43,51` calls it.
   - No `internal/` file calls it. Task TASK-377.

2. PATH and resolved make are not captured at add (spec sec 5, D7). Sure: high.
   - `internal/job/job.go:75` defines `EnvRef`, but nothing fills it.
   - `internal/tick/tick.go:853` and `:938` say the field is unpopulated.
   - `internal/cli/add.go` captures no environment.
   - Partial: the run-log header records a make path
     (`internal/runlogs/runlogs.go:61`). That is per run, not stored on the job.
   - Task TASK-378.

3. `ui.lock` is not taken outside tests (spec sec 13 Q9). Sure: high.
   - No non-test call to `AcquireLock("ui")`.
   - `internal/cli/run.go:155-167` and `internal/tick/tick.go:574` take only
     the per-folder run lock (`runlock.Name`).
   - `internal/tick/tick.go:419-429` gives in-process UI fairness only.
   - Impact: medium. Same-folder manual runs and tick runs cannot overlap.
     Different folders can run a UI job and a manual run at the same time, and
     two processes can run UI jobs together. Task TASK-379.

4. `away-list-here` says "Built", but its main parts are missing. Sure: high.
   - `openspec/changes/away-list-here/proposal.md:4` says Built.
   - `pathutil.Normalize` only cleans text, so no junction or subst resolution.
     `EvalSymlinks` is used only in `internal/sched/sched.go:242`.
   - No `shown_dir` field or code path.
   - Short job numbers are TASK-322, still To Do
     (`backlog/tasks/task-322 - away-short-job-numbers.md`). Not duplicated here.
   - Task TASK-380 covers `shown_dir` and junction/subst. TASK-322 covers numbers.

5. No power and sleep warnings at add (spec sec 4.3 step 4). Sure: medium-high.
   - `away-spec.md` step 4 requires warnings.
   - `internal/cli/add.go` has no power or sleep check.
   - `internal/cli/list.go:623-624` prints "battery: TODO" and "sleep: TODO".
   - Task TASK-381.

6. Admission snapshot tripwire is not used at add (spec sec 4.4, sec 12 item 4).
   Sure: high on absence. Likely a spec-text fix.
   - The DRY=1 probe that the tripwire guarded was removed by D36/D37.
     Add never runs the target now.
   - `progress.md:96` (D3) still accepts the tripwire.
   - No tripwire in the add path.
   - Only comments in `internal/makefile/makefile.go:25,225` mention it.
   - Decision needed: keep a tripwire with `make -n` at add, or drop it from the
     spec. Task TASK-382 does the spec text and records the choice.

## Outdated text (spec and proposals)

Fix these in the same change as the gaps. No code change needed.

- `away-spec.md` sec 4.2-4.4: 4.3 step 5 and 4.4 still describe the DRY=1
  probe (5-minute cap, progress markers, tripwire). D36/D37 replaced it with
  make `-pq` discovery and a `make -n` status-line check (sec 4.3a).
- `away-spec.md` sec 12 item 4: DRY branch and tripwire test. Same cause.
- `away-team` proposal:
  - Still says admission is a DRY=1 probe (line 27).
  - Says the default cap is 20m (line 105). D57 sets 45m.
  - Says task XML is read back (line 47). D29 and TASK-374 use cmdlets, no XML.
  - Lists no exit code 143 (D56). Spec sec 3 lists it.
  - Status says "Built on main" while sec 4.3 DRY behaviour is not built.
- `away-bare-invocation`: Status line says "Approved". Its Status section says
  DONE on main (commit f4ffee4). Update the status line.
- `away-tasks-refresh`: Status says "Approved, not built". Not verified in
  the Makefile. Check before changing.
- `away-hook-callback-fast`: Status says "Approved, not built". Spec sec 11
  says the hooks are implemented (TASK-338). Check before changing.

## Makefile conventions (decided, Project Director, 2026-12-16)

- The Makefile stays bash-based; `##@` section headers are not required.
- Our variables are lowercase (done). Recorded in the repo's `CLAUDE.md`.

## Follow-up: not investigated

These areas were not checked by the audit. Each needs its own pass.

- away-prefix-matching
- away-run-logs (only the junction and prune code was seen)
- away-stacked-help: the 24-line budget for `-h` is not measured
- away-completion
- away-test-suite
- away-scenario-sim
- away-team `tasks.md`
- away-agent-tasks: resume and remaining parts
- `help-layout.md` column rules
- spec sec 6.2 hang-around behaviour
- spec sec 7.2 sleep warnings (only the add side is covered by gap 5)

## Context

- The audit ran as a haiku subagent at low effort. TASK-375 code was still
  uncommitted when it ran. Its summary is in
  `.prompts/2026-12-16-1945-claude-haiku-spec-deviation-audit.md` in the away repo.
- Lesson (a): D38 replaced the 3-stall-tick rule with identical-output hashing.
  Agent jobs never print identical output: 570 runs, 570 distinct endings.
  Job 3g reached 564 stall ticks. D61 and TASK-376 restore the 3-tick rule.
- Lesson (b): `away disable` did not stop a running tick-all supervisor.
  D60 and TASK-375 fix it. The running target is not stopped.
- Lesson (c): a spec requirement can be left unbuilt while its proposal reads
  as done. Acceptance must check the code, not the status line.
- TASK-375 is not part of this proposal; TASK-376 is its task 1.
