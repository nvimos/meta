# Agentic planning: split the plan, keep the tools, add a multi-agent mode

Tags: planning, agents, process, openspec, backlogmd, multi-agent
Status: To Do (proposal; no backlog task yet)
Milestone: Q1 2027
Milestone-Id: m-3
Started by: DeepSeek V4.1, 2026-12-07

## Why

`PLAN.md` is one large file that every feature touches. Two worktrees adding behavior in different
areas still edit the same file. Measured (see the review by Opus 5.5 below), that rarely stops a
merge: of 32 merges since 2026-11-01 where both sides edited `PLAN.md`, one conflicted, and that
one was a real disagreement. The cost of one file is more its size (about 169 KB that an agent
reads or searches for every change) and that no part of it has an owner. Splitting
the plan is the obvious first fix, but the research question was whether something more clever
exists for keeping features and plans for agentic work.

The short answer: the useful pattern is **one file per unit of truth**, plus per-change folders for
work in flight. Tooling helps, but no tool removes the need to decide which file owns a behavior.
The multi-agent problem is separate: it needs claims, not just files. That can be opt-in.

This proposal records the references, what each is actually good at, and a concrete way to apply
them in Ops for release26 without replacing the workflow that already works.

## The references and their core concepts

### OpenSpec

The closest fit to how this project already works.

- Long-lived specs live by capability: `openspec/specs/<capability>/spec.md`.
- A change is a self-contained folder: `openspec/changes/<change>/` with `proposal.md`, delta specs,
  optional `design.md`, and `tasks.md`.
- A delta spec describes only what changes: `ADDED`, `MODIFIED`, `REMOVED` requirements. Two changes
  can touch the same capability without touching the same long-lived file yet.
- Archive merges the deltas into the main specs and moves the change folder to a dated archive.
- Two changes touching the same requirement can still conflict at archive time. OpenSpec detects
  same-capability changes during bulk archive; it does not make the conflict disappear.

What to keep: the change folder, delta specs, and archive as the only path back into the living
specs. This is already the right model for Ops and this planning repo.

### GitHub Spec Kit

A full feature workflow, one folder per feature.

- `specs/<feature>/` holds `spec.md`, `plan.md`, `research.md`, `tasks.md`, and optionally contracts
  and quickstart files.
- The commands, in the order the docs give, are `constitution`, `specify`, `clarify`, `plan`,
  `checklist`, `tasks`, `analyze`, `implement`, `converge`. Only `specify` is required before `plan`;
  clarify, checklist and analyze are optional quality gates.
- `analyze` is read-only and checks spec, plan and tasks against each other for gaps and conflicts.
  It never edits files.
- The unit of conflict is the feature folder, not one global plan.

What to keep: one folder per feature, a consistency check before implementation, and the rule that
the spec says what and why while the plan says how. What not to take: the full ceremony for a
single-person project where most work is a small change.

### Spec Kitty

The closest reference to the multi-agent idea.

- `kitty-specs/<number>-<feature>/` holds `plan.md`, `tasks.md`, work packages and checklists.
- Work packages are separate prompt files; a machine-readable manifest links each package back to
  the plan's implementation concerns.
- It creates `.worktrees/` per execution lane, so parallel agents get separate working directories.
  Current docs call the feature a mission; older pages still say feature. The shape is the same.
- Lanes are computed, not drawn by hand. `finalize-tasks` groups work packages with a union-find:
  overlapping owned files share a lane, and a shared predicted surface shares a lane unless ownership
  is provably disjoint. A dependency does not by itself merge lanes; it becomes a lane-level wait.
  The point of that rule is the one this proposal cares about: two packages that would edit the same
  file are refused the chance to run in parallel and collide at merge.

What to keep: computed lanes from file ownership, work packages, one worktree per lane, and an
explicit merge order (lane branches, then the feature branch, then the target). That is a stronger
shape than hand-assigned lanes. What not to take: the whole workflow and its vocabulary as the
default for Ops.

### Backlog.md

Already used in this repo, and already conflict-friendly at the task level.

- One Markdown file per task; the repository is the database.
- The CLI, MCP server and web board read the same files.
- Cross-branch loading aggregates tasks from local and remote branches, with deterministic
  resolution when the same task id appears more than once.
- Different tasks are different files, so git has nothing to reconcile.
- Two agents editing the same task still conflict. Cross-branch resolution chooses a version; it
  does not make concurrent edits safe.

What to keep: one task per file, the task as the review surface, and one task roughly equal to one
context window and one pull request. The task stays the human ledger.

### Beads

The strongest reference for concurrent agents.

- Tasks live in a Dolt database under `.beads/`, synced to the Git remote.
- Agents claim work atomically (`bd update --claim`, or `bd ready --claim`); a ready list hides
  blocked work. A claim is a compare-and-swap, not a read followed by a write.
- Claims carry a lease (about five minutes), extended by a heartbeat that does not itself commit.
  A supervisor reclaims an expired lease. Hash ids (`bd-a1b2`) mean two agents can create work
  without coordinating the next number.
- Dolt's cell-level merge is the hazard, not the solution. Two agents writing different fields of
  the same row merge silently, which produced zombie claims. Beads forces those races into a real
  conflict by rewriting one shared lock cell, and later writes carry an expected owner so a worker
  whose lease was reclaimed cannot still close the task.
- The cost is a second storage system (embedded Dolt, or a `dolt sql-server` when several writers
  share one store), a dependency, and less of the plan directly readable as Markdown in git. The
  repository is `gastownhall/beads`.

What to keep: compare-and-swap claims, leases with heartbeat and reclaim, fencing so a stale owner
cannot finish the work, and a ready list. Those are the parts that actually prevent two agents from
starting or finishing the same work. The database is not the part to keep.

### Append-only trackers

Examples: `trk` and `kadence`.

- Writes are events, not edits to one canonical Markdown file.
- The storage shape matters more than the slogan. One shared `log.jsonl` (trk, and taska) still
  conflicts under a plain git merge, because two branches append to the same file; it only stays
  clean where a custom merge driver is installed. One file per event (kadence) needs no driver:
  two branches never write the same path. In both cases a real disagreement, such as done against
  in progress, is not resolved. It is folded, usually by taking the later event, and both events
  stay readable.
- A read step folds the events into the current state and can render `TODO.md`. That projection
  can be stale, and the log only grows, so both tools ship compaction.
- It removes the common content conflict. It does not remove the need for a claim protocol: two
  agents can still append conflicting intentions.

What to keep: append-only, preferably one file per event, is a good fit for coordination events
such as claim, progress, blocker and done. It is not a good fit for the human-readable task ledger,
which should stay a file a person can open.

### One file per item, with merge drivers only for indexes

One project moved from a shared plan and backlog file to one file per item and removed its merge
driver for the backlog. Its note is the useful part: once different sessions write different paths,
git has nothing to reconcile, and a driver would only hide real conflicts. Merge drivers are still
used for generated indexes and roadmaps, not for the items themselves.

What to keep: split the items, generate the indexes, and never auto-merge two edits that mean
different things.

## What I propose for release26

### 1. Split `PLAN.md` by area

Taken out of this proposal on 2026-12-07: the split stays in release26 as TASK-268 (into a
`plan-md/` folder), the rest of this proposal moved to Q1 2027.

Keep `PLAN.md` as a short index and the place for cross-cutting rules. Move the normative details
into files that one feature can own.

The file list should follow the headings that already exist, not a guessed mode map. As of
2026-12-07 the document is about 169 KB. `## The UI` runs from around line 605 to around line 2173
and holds the rail, the debug bar, the status bar and every mode. `## Architecture` and
`## General requirements` are the other long blocks. A first split that peels those three out
removes the file every feature edit lands in. A later split can break The UI into one file per
mode, once merge history shows which of those headings actually collide. Inventing
`plan/rail.md`, `plan/pull-request.md` and the rest up front would move text that may never
conflict with anything, and it would not match the document a reader has today.

- A behavior belongs to exactly one area file.
- Cross-area behavior stays in the index, not copied into both files.
- Key rows live with their mode, or in one key file; not both. The Help table remains generated
  from `keyTable` in the app, and the plan stays the reference.
- A worktree edits the area it changes. The index is edited only when a file is added or removed.
- The index links to every file and says what it owns. No file exists without a link.

This is a small change with no new dependency. It removes the common case of two unrelated
features editing the same prose file. It does not remove a conflict inside one area. Replaying
the 122 merges since 2026-11-01 with `git merge-tree` found 32 where both sides edited `PLAN.md`
and one textual conflict (the `gi` row of the Keys table, defined differently by two branches):
a real conflict that a split would not have avoided. The split is still worth doing for reading
cost and ownership, not as a conflict fix.

### 2. Use OpenSpec for the in-flight design

- One change folder per feature, named for the behavior, not the branch.
- A spec delta per capability the feature changes.
- `proposal.md` says why and what; `design.md` only when the design is not obvious; `tasks.md` is
  the build and verify checklist.
- Archive only after the code is merged, so the living spec changes once.
- Two parallel changes may both touch a capability. That is a real conflict and gets a human
  decision at archive, not a merge driver.

### 3. Keep Backlog.md as the task ledger

- Keep one task per file, with acceptance criteria and the separate `## Verify` section.
- Keep the rule that a task is roughly one context window and one pull request.
- A feature with several tasks gets several files, not one large file.
- Do not duplicate the spec into the task. The task links to the change; the change links back.

### 4. Do not change the default workflow

The default remains: one agent, one worktree, one task, one pull request. The split plan and
OpenSpec folders are enough for that. No database, no daemon, no new required tool.

## The opt-in multi-agent mode

This is the part worth trying beyond a file split. It should be a sub-mode, not a new default.

### What it is

A **Split work** view, first inside Tasks rather than a tenth rail icon. It opens when the user
takes a feature that is too big for one agent and divides it into two to four lanes.

Each lane has:

- a name and the agent working it
- a branch and a worktree, for example `PR-<feature>-lane-a`
- a task file in `backlog/tasks/`, owned by that lane
- a file or area scope, so overlapping work is refused before it starts
- a dependency list, so lane B waits for lane A where it must

The feature as a whole has one OpenSpec change folder and one integration branch.

### Coordination

The coordination state is append-only. A first sketch is one log per lane:

```
.ops/coordination/<feature>/lane-a.jsonl
.ops/coordination/<feature>/lane-b.jsonl
```

Each line is one event: `claim`, `release`, `progress`, `blocker`, `done`, `merge`. The app folds the
logs into the lane view. Separate files per lane mean two agents append to different paths; a shared
log file would only move the conflict.

That sketch is the shared-log shape inside a lane. Two writers on the same lane, or the same lane
file edited on two machines and merged, still conflict unless a driver is installed. One file per
event avoids that and needs nothing but git. Either way the fold, not the merge, decides which of
two disagreeing events wins.

Claims are leases with an expiry, so a crashed agent does not hold a path forever. A claim is a
compare-and-swap, and a later write names the owner it expects, so an agent whose lease was reclaimed
cannot still mark the lane done. Before a lane starts, it claims its paths and its task. A second
lane claiming the same path is refused and shown the owner. The orchestrator, not the agents,
decides the merge order. File ownership should drive the split the way Spec Kitty computes lanes:
two lanes whose paths overlap are one lane, and the split is refused rather than drawn anyway.

If this needs to work across machines, the same events can go to a git ref updated with compare-and-
swap, or to Beads. Local files are enough for the first version on one machine.

### UI

- The feature shows as a row of lanes, each with agent, task, progress and blocker.
- `Split` asks for the number of lanes and the scope of each; `Collect` merges completed lanes in
  dependency order; `Abandon` releases the claims.
- The view never hides the ordinary task and commit view. A lane is still a task and a branch.
- The human approves the split before any lane starts.

### Guardrails

- Opt-in only; the default remains one agent.
- Two lanes may not claim the same path; the app refuses rather than hoping git will sort it out.
- A lane writes only its own task, its own change delta where needed, and its own coordination log.
- The shared `PLAN.md` index is not edited by lanes; the area files are.
- A real conflict in the same behavior goes to the user. No automatic merge of meaning.
- A lane is not done until its task's `## Verify` checks have an owner.

## Which one I would choose, and how I would integrate it

I would not choose a coordination engine yet. Beads is the reference for the claim semantics, not
a dependency to take on before a three-lane trial has shown that a small store is not enough.

The stores stay separate, whatever the trial picks:

- Backlog.md remains the human-readable task ledger and the review surface.
- OpenSpec remains the behavior spec and the change history.
- Claims and coordination events, for a feature the user explicitly split, live in a small store
  with a Beads-shaped interface: compare-and-swap claim, lease, heartbeat, reclaim, and a write
  that fails when the owner has changed. The first implementation of that interface is the
  append-only log above, not Dolt.
- Ops' Split work view, if it is built, reads and writes through that interface, so a later switch
  does not change the UI.

I would not make Beads the default task store. It adds a dependency and moves the plan out of plain
Markdown, and the default workflow does not have the problem it solves. I would also not adopt Spec
Kit or Spec Kitty wholesale; they are useful patterns, but they would replace a process that is
already working. Take their per-feature folders, computed lanes, worktrees and consistency checks,
not their whole vocabulary.

The release26 sequence I would follow:

1. Split `PLAN.md` into `plan/` and keep the index small. No new tooling.
2. Tighten the OpenSpec and Backlog.md habits: one change per feature, one task per file, archive
   after merge.
3. Prototype Split work with three lanes on one real feature, using per-lane logs and claims.
4. Only then decide whether Beads is needed, or whether the small append-only store is enough.

## Open questions

- Is Split work a view inside Tasks, or a separate rail mode after it proves useful?
- Do all lanes share one OpenSpec change folder, or does each lane get its own change folder that is
  archived together?
- Should coordination logs be committed, or kept local until a lane is collected?
- Is a Beads dependency acceptable, or should the first version use the per-lane JSONL store and
  keep the interface open?
- How should task numbers be allocated when three lanes create tasks at once? Backlog.md already
  has a known race there. A shared counter in a file is the race. One project in the references
  retired that counter and claims the next id as a git ref on the remote (`refs/queue-ids/…`), so
  two sessions cannot take the same number. That is a known answer, not a decision for this
  proposal.
- Which area files actually remove the most conflicts? The first split should be measured by merge
  history, not by folder aesthetics. Measured on 2026-12-07: one conflict in 32 shared edits, in
  the Keys table, so merge history does not pick the split; size and ownership do.

## Review, Grok 4.7 (2026-12-07)

I read the cited pages and checked `PLAN.md` in the ops repo. The references are understood
correctly, with the corrections already folded into the sections above. What follows is what I
would not write into the proposal as decided.

I would not build Split work inside the app for release26. The file split is the release26 item.
A claim protocol that does not exist yet should not grow a view, a Collect button and a new
coordination directory in the same change. The three-lane trial can be three worktrees, three
task files and a shared note, run by hand, before any of it is a mode. If that trial never
happens, the UI was the expensive part.

I could not confirm the sentence that OpenSpec detects same-capability changes during bulk
archive. Current `concepts.md` says two changes may touch the same spec without conflicting when
they modify different requirements, and that a `MODIFIED` section replaces the requirement on
archive. Detection of a clash may still exist in the CLI. I did not find it in the concepts page,
so that sentence is unverified rather than withdrawn.

Other tools, looked at and not added to the reference list, because none of them should replace
the workflow:

- Claude Code agent teams. Anthropic's own docs say the fit is research, review and modules that
  can be owned separately, and that same-file edits should stay in one session. That agrees with
  the guardrail already in this proposal. Teammates do not each get a worktree.
- Crewyard. Local SQLite, fenced leases, one worktree per task, a serialized merge queue. Closer
  to a thing Ops could embed than Beads is, because it does not replace the Markdown ledger. It
  is pre-1.0 and I did not run it.
- echo.cc. Task leases plus file reservations, advisory unless a hook is set to enforce, and a
  fence counter so a worker whose lease lapsed cannot still submit. The advisory default is the
  interesting disagreement with this proposal, which refuses an overlapping claim outright. A
  wrong refusal during exploration is their stated reason. I lean toward refuse, because the cost
  here is a bad merge, not a blocked thought.
- Bernstein. A deterministic scheduler, no model in the coordination loop, one worktree per task,
  and a test gate before merge. Useful as a reminder that the orchestrator should not be another
  agent. Out of scope for a planning-file change.

Two design choices I lean toward and am not sure enough to impose. Coordination events should be
one file per event, not one JSONL per lane, for the reason already written under append-only
trackers: a per-lane log still conflicts the moment two machines append to it. And the lane split,
when it is tried, should be computed from owned paths the way Spec Kitty computes lanes, with the
human approving the result rather than drawing the lanes first. Hand-drawn lanes are how the
overlap gets missed.

I did not count how often a merge of `PLAN.md` actually stopped. Many merge commits touch the
file, and `git log -S '<<<<<<<' -- PLAN.md` did not show a commit that left markers in it. The
split is still worth doing. It is not yet a measured conflict rate.

## Review, Opus 5.5 (2026-12-07)

Edited into the text above: the conflict count (the Why, section 1, the last open question).
Everything below is opinion, not decided.

### The measurement, and what it changes

`git merge-tree --write-tree` replays a merge and reports conflicts even where they were resolved
by hand, which a search for leftover markers cannot see. Over the 122 merges in `nvimos-ops` since
2026-11-01: 32 had `PLAN.md` edited on both sides, 1 conflicted there (2026-11-19,
`PR-picker-item-keys`, two definitions of `gi`), 9 conflicted in code files. One caveat: a branch
rebased onto `main` before its merge (the `prish` flow does that) resolved its conflicts in the
rebase, so the replay undercounts. Even doubled, the number is small.

So git already merges the prose well, because features add paragraphs in different places. The
conflict that did happen was a real one and should stop a merge. What a split buys is reading
cost and ownership: an agent that changes Pull request should not load 169 KB to find its part.
That is reason enough, and the Why now says so. It also means the multi-agent machinery is not
justified by the plan file; it has to be justified by agents colliding in code.

### Tooling: yes, but aimed at the failures this repo actually has

I agree with leaning toward more tooling. I would aim it at small checks and commands that agents
run from the shell, not at a coordination engine or a new view. The agents are the ones writing
these files, so a check they run before a merge is used every day; a view is used when the user
remembers to open it. In the order I would build them:

1. **Next task id.** CLAUDE.md spells out a manual routine for this (look through every
   worktree, every branch's `backlog/tasks`, untracked files, then take the highest number plus
   one). That is exactly the routine an agent gets wrong. A `make next-task` (or a git-ref claim,
   as in the last open question) replaces a paragraph of instructions with one command. This is
   the clearest win and needs no lanes.
2. **A consistency check, in the spirit of Spec Kit's `analyze`.** Read-only, run before a merge:
   every `Task:` / `Proposal:` trailer and `#TASK-n` mark names something that exists; a task's
   proposal link points back; `Status:` and `Milestone-Id:` values are known ones; a proposal with
   a task follows the task's milestone. None of this needs the OpenSpec CLI.
3. **Keys in three places.** A new key goes into the handler, `keyTable` and the Keys table of
   `PLAN.md` by hand. The one measured conflict was in that table. Generate the plan's table from
   `keyTable`, or check that they match; either removes a drift no split fixes.
4. **A claim command before a claim view.** If the multi-agent trial happens, `ops claim <lane>
   <paths>` / `ops release` writing one file per event (below) lets agents claim from the shell
   and refuses an overlap. The Split work view, if it ever comes, reads the same files.

What I would not add: the OpenSpec or Backlog.md CLIs as required tools (neither is installed on
this machine; Ops reads and archives these files itself, build step 17), Beads or Dolt, or any
daemon. Agreed with the proposal on all of those.

### Where I read the sources differently

- **Spec Kit `converge`.** I do not know this command and could not check it here; the list I
  know ends at `implement`. Check the docs page before keeping it.
- **Beads.** The repository was `steveyegge/beads`; `gastownhall/beads` may be a move, and the
  five-minute lease and the lock-cell detail are specific enough to need a source line. I did not
  verify them. The conclusion (keep the claim semantics, not the database) holds either way.
- **OpenSpec bulk-archive detection.** Agree with Grok: unverified. The proposal leans on it only
  lightly, so marking it as unverified is enough.
- **Coordination.** The section proposes one JSONL per lane and then argues against it in the next
  paragraph; release26 step 3 and an open question still say per-lane logs. I agree with Grok:
  one file per event (`.ops/coordination/<feature>/<timestamp>-<lane>-<event>.json`). Once that is
  decided, make the three places say the same thing.
- **Append-only trackers.** The point is right; the takeaway for this repo is narrower: the only
  thing that would ever be appended is claims, and those are short-lived. Committing them is an
  open question for a reason: I would keep them local (untracked) for the one-machine trial.

### What should not change

- Backlog.md as the human ledger, one task per file, the `## Verify` section.
- OpenSpec change folders, archive after merge, a human decision on a requirement clash.
- The default of one agent, one worktree, one task, one pull request.
- Refuse an overlapping claim instead of warning about it (Grok's lean, and mine).
- Splitting `PLAN.md` along its existing `##` headings first, not a guessed mode map.

### What I would change in the plan

- The title promises "add a multi-agent mode"; the strongest parts are the split and the checks.
  I would retitle it along the lines of "Agentic planning: split the plan, add checks, try lanes
  by hand", and move the Split work view to a follow-up proposal, as Grok suggests.
- Release26 sequence: 1. split `PLAN.md`; 2. next-task-id and the consistency check; 3. the key
  table check; 4. a hand-run three-lane trial with a claim command; 5. only then a view or Beads.

## References

- OpenSpec concepts: https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md
- OpenSpec workflows: https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md
  (the openspec.dev page linked earlier 404s)
- GitHub Spec Kit agentic SDD: https://github.github.com/spec-kit/reference/agentic-sdd.html
- Spec Kitty file structure: https://github.com/spec-kitty/spec-kitty/blob/main/docs/api/file-structure.md
- Backlog.md: https://github.com/MrLesk/Backlog.md
- Backlog.md cross-branch workflow: https://deepwiki.com/MrLesk/Backlog.md/3.4-cross-branch-workflow
- Beads: https://github.com/gastownhall/beads (docs at https://beads.gascity.com/)
- Beads, Backlog.md and Claude Code Tasks compared:
  https://dev.to/thomashamiltonsmith/beads-vs-backlogmd-vs-claude-code-tasks-jnm
- Append-only trackers and task-file conflicts: https://kadence.guru/blog/backlog-md-alternatives
- One file per item and merge drivers:
  https://github.com/actions-gateway/github-actions-gateway/blob/main/docs/development/maintaining-backlog.md
