# Agentic planning: split the plan, keep the tools, add a multi-agent mode

Tags: planning, agents, process, openspec, backlogmd, multi-agent
Status: To Do (proposal; no backlog task yet)
Milestone: release26
Milestone-Id: m-0
Started by: DeepSeek V4.1, 2026-12-07

## Why

`PLAN.md` is one large file that every feature touches. Two worktrees adding behavior in different
areas still edit the same file, so the merge is often a conflict in prose, not in code. Splitting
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
- The commands are `specify`, `clarify`, `plan`, `checklist`, `tasks`, `analyze`, `implement`,
  `converge`.
- `analyze` is read-only and checks spec, plan and tasks against each other for gaps and conflicts.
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
- Dependencies between lanes are explicit, not left to the agents to discover.

What to keep: lanes, work packages, per-lane worktrees, and dependency order. That is the shape of
the opt-in multi-agent mode proposed below. What not to take: the whole workflow and its vocabulary
as the default for Ops.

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
- Agents claim work atomically; a ready list hides blocked work.
- It is built for several agents working at once, with hash ids and explicit dependency state.
- The cost is a second storage system, a dependency, and less of the plan directly readable as
  Markdown in git.

What to keep: atomic claims, leases, and a ready list. Those are the parts that actually prevent two
agents from starting the same work. This is the model to borrow for the opt-in multi-agent mode.

### Append-only trackers

Examples: `trk` and `kadence`.

- Writes are events appended to a log, not edits to one canonical Markdown file, so two writers do
  not edit the same lines.
- A read step folds the events into the current state and can render `TODO.md`.
- It removes the common content conflict, but it does not remove the need for a claim protocol:
  two agents can still append conflicting intentions.
- Logs need folding, compaction and a story for what the user sees.

What to keep: append-only is a good fit for coordination events such as claim, progress, blocker and
done. It is not automatically a good fit for the human-readable task ledger.

### One file per item, with merge drivers only for indexes

One project moved from a shared plan and backlog file to one file per item and removed its merge
driver for the backlog. Its note is the useful part: once different sessions write different paths,
git has nothing to reconcile, and a driver would only hide real conflicts. Merge drivers are still
used for generated indexes and roadmaps, not for the items themselves.

What to keep: split the items, generate the indexes, and never auto-merge two edits that mean
different things.

## What I propose for release26

### 1. Split `PLAN.md` by area

Keep `PLAN.md` as a short index and the place for cross-cutting rules. Move the normative details
into files that one feature can own:

```
PLAN.md                  index, general UI rules, links
plan/rail.md             mode rail, debug bar, active-directory header
plan/shell.md            shell, keys that belong to no mode, windows and focus
plan/pull-request.md     Pull request mode
plan/changes.md          Changes mode
plan/add-ignore.md       Add and Ignore plus Ignore panes
plan/history.md          History and Log
plan/tasks.md            Tasks, Repos, Settings, Help
plan/keys.md             the combined key table
plan/files-layout.md     lib/ layout and ownership
plan/build-notes.md      make targets, CI, Mac runner, fixtures
```

The exact grouping can change; the rule matters more than the file names.

- A behavior belongs to exactly one area file.
- Cross-area behavior goes in `PLAN.md` or `plan/shell.md`, not copied into both.
- Key rows live with their mode, or in `plan/keys.md`; not both. The Help table remains generated
  from `keyTable` in the app, and the plan stays the reference.
- A worktree edits the area it changes. The index is edited only when a file is added or removed.
- The index links to every file and says what it owns. No file exists without a link.

This is a small change with no new dependency. It removes the common conflicts between unrelated
features.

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

The coordination state is append-only and per lane:

```
.ops/coordination/<feature>/lane-a.jsonl
.ops/coordination/<feature>/lane-b.jsonl
```

Each line is one event: `claim`, `release`, `progress`, `blocker`, `done`, `merge`. The app folds the
logs into the lane view. Separate files per lane mean two agents append to different paths; a shared
log file would only move the conflict.

Claims are leases with an expiry, so a crashed agent does not hold a path forever. Before a lane
starts, it claims its paths and its task. A second lane claiming the same path is refused and shown
the owner. The orchestrator, not the agents, decides the merge order.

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

If I had to choose one of these as the coordination engine, I would choose **Beads** for the
multi-agent mode, and keep OpenSpec and Backlog.md for everything else.

Beads is the only reference that treats concurrent agents as the main problem rather than a side
effect: atomic claims, leases, a ready list and dependency state. That is exactly the part a
home-grown append-only log would have to reinvent. The integration would be narrow:

- Backlog.md remains the human-readable task ledger and the review surface.
- OpenSpec remains the behavior spec and the change history.
- Beads, or a small interface with a Beads-shaped implementation, holds only claims and coordination
  events for a feature that the user explicitly split.
- Ops' Split work view reads and writes through that interface, so a later switch to a local
  append-only store or another engine does not change the UI.

I would not make Beads the default task store. It adds a dependency and moves the plan out of plain
Markdown, and the default workflow does not have the problem it solves. I would also not adopt Spec
Kit or Spec Kitty wholesale; they are useful patterns, but they would replace a process that is
already working. Take their per-feature folders, lanes, worktrees and consistency checks, not their
whole vocabulary.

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
  has a known race there.
- Which area files actually remove the most conflicts? The first split should be measured by merge
  history, not by folder aesthetics.

## References

- OpenSpec concepts: https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md
- OpenSpec workflow: https://openspec.dev/docs/the-workflow
- GitHub Spec Kit agentic SDD: https://github.github.com/spec-kit/reference/agentic-sdd.html
- Spec Kitty file structure: https://github.com/spec-kitty/spec-kitty/blob/main/docs/api/file-structure.md
- Backlog.md: https://github.com/MrLesk/Backlog.md
- Backlog.md cross-branch workflow: https://deepwiki.com/MrLesk/Backlog.md/3.4-cross-branch-workflow
- Beads, Backlog.md and Claude Code Tasks compared:
  https://dev.to/thomashamiltonsmith/beads-vs-backlogmd-vs-claude-code-tasks-jnm
- Append-only trackers and task-file conflicts: https://kadence.guru/blog/backlog-md-alternatives
- One file per item and merge drivers:
  https://github.com/actions-gateway/github-actions-gateway/blob/main/docs/development/maintaining-backlog.md
