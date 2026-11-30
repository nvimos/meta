# assign tasks and proposals to milestones by hand

Tags: tasks, milestones
Status: Needs Test, for TASK-226. Built 2026-11-28 (ops `43b2c65`); the hands-on check is left.
Milestone: release26
Milestone-Id: m-0

## Why

The Milestones view groups the OpenSpec changes, but where they land is mostly worked out by the
app, not chosen. A change goes to the milestone its task names in the task's `milestone:` field,
else to the dated milestone its archive date falls in, else to "Next". The only way to plan a change
for a milestone is to open its task file and type the field by hand, and a proposal without a task
cannot be planned at all: it sits in "Next" until it is archived.

Planning is the point of milestones. Deciding "this goes into 2027 Q1, that one waits" should be a
click where the item is shown, for a task and for a proposal alike.

## The idea

Every proposal gets exactly one owner of its milestone, so two files can never disagree:

- a proposal linked to a task follows the task: the task's `milestone:` field (Backlog.md's own
  field) is the one place it is written
- a proposal without a task carries its own line in `proposal.md`, next to its status:
  `Milestone: 2027 Q1`
- a proposal with a task ignores a `Milestone:` line of its own; the detail says where the value
  comes from

What the app works out today stays as the fallback: an unplanned archived change goes to the
milestone of its archive date, an unplanned open one to "Next". A milestone chosen by hand always
wins.

The milestones themselves are Backlog.md's own milestone files, not a list Ops invents. Backlog.md
keeps each milestone as a file in `backlog/milestones/` (`m-0 - release-1.0.md`, with an id, a
title, an optional due date and a description) and moves a completed one to
`backlog/archive/milestones/`. Ops reads those, and its "New milestone…" creates one in the same
format, so the Backlog.md CLI and Ops see the same milestones. The deprecated `milestones:` list of
Backlog.md's `config.yml` and a root `milestones.md` are not used. A name that has no file yet
(typed in a task by hand) is still a planned milestone of its own, dated by its name when it reads
as one (`2027 Q1`, `2027-03`, `2027`); without any milestone files the archive months stand in.

A task stores both the name and the id of its milestone: `milestone: Release 1.0` (Backlog.md's key)
and `milestone_id: m-0` next to it. A proposal without a task does the same with `Milestone:` and a
`Milestone-Id:` line right under it; a proposal without a `Status:` line gets the two lines as a
paragraph of their own under its title. The id is what keeps a plan when a milestone is renamed: Ops
reads by the id first when it names a milestone file, else by the name, matched against the ids and
then the titles, ignoring case. When the two disagree the id wins, and the next edit through Ops
writes the current title back: of the task into `milestone:`, of a task-less change (its proposal,
or a box in its `tasks.md`) into `Milestone:`. Just reading never rewrites a file. `milestone_id`
is an Ops key that Backlog.md doesn't know, so its CLI may drop it when it rewrites a task; the name
is then the fallback.

Storing both is a decision, not a workaround to revisit: Backlog.md keeps `milestone:` as a free
string, and its documentation doesn't say whether its CLI writes the id or the title there. Ops
writes the title (readable, and what Backlog.md's own lookup matches) plus the id, and reads either,
so a task written by Backlog.md resolves whichever it holds.

## Use cases

**Planning a task.** Mira opens TASK-140 in the Tasks mode. Under Status and Priority there is now
a Milestone line showing "No milestone". She clicks it, picks "2027 Q1" from the list of
milestones, and the line shows it at once. The task file gets `milestone: 2027 Q1`; its change
moves to 2027 Q1 in the Milestones view.

**Planning a proposal without a task.** Mira opens the change `ops-pdf-pages`, which has no task.
Its properties show the same Milestone menu. She picks "New milestone…", types "v1 launch" and the
due date 2027-05-31. Ops creates `backlog/milestones/m-3 - v1-launch.md`, and the proposal gets
`Milestone: v1 launch` and `Milestone-Id: m-3` under its `Status:` line. "v1 launch" shows up in
the Milestones view with its due date.

**Renaming a milestone.** Mira renames "v1 launch" to "Launch" with the Backlog.md CLI. The tasks
that carry `milestone_id: m-3` stay in it; the next time Ops edits one of them, its `milestone:`
line says "Launch" too.

**Planning a proposal with a task.** On the change `ops-ignore-pane`, linked to TASK-88, the menu
changes TASK-88's `milestone:` field, and the tooltip says so ("from TASK-88"). The proposal file
is not touched.

**Moving things around in the Milestones view.** In the milestone "Next", Mira right-clicks a
change and picks "Move to… 2027 Q2". It moves at once; the change and its task are written the same
way as from the detail panels. "No milestone" takes the plan off again, and the change falls back
to its archive date or "Next".

## Technical

- model: `Change.milestone`, the value of the first `Milestone:` line of `proposal.md`
  (`Change.milestoneLine` its index), parsed once like the other change fields
- placement (`Workspace._planMilestones`): `planned(c)` is the task's `milestone` when the change
  has a task, else `c.milestone`; `planMilestones` itself does not change
- edits (`lib/tasks/edits.dart`): `taskMilestoneEdit` (like `taskPriorityEdit`: the field replaced,
  added before the closing `---`, removed for '') and `changeMilestoneEdit` (the line replaced,
  inserted after `Status:` or else after the title, removed for '')
- `Workspace.setTaskMilestone(t, name)` and `setChangeMilestone(c, name)`, the second going to the
  task when there is one; optimistic through `edit()`, a `UiTiming` span `tasks.setMilestone`
- UI: a `MilestoneMenu` (a `PopupMenuButton`: "No milestone", the milestones by date, "New
  milestone…" with a name field) in the task's and the change's properties; the rows of a
  milestone's changes get a right-click menu (`showMenu`) with "Move to…" entries
- every new clickable has the pointer cursor and a tooltip
- milestone files (`lib/tasks/parse.dart`): `parseMilestoneFile` reads `id`, `title`, `due_date`
  and `## Description`; `milestoneFilename` (the title lowercased, whitespace to hyphens,
  `<>:"/\|?*` removed, at most 50 characters), `nextMilestoneId` (one above the highest in both
  folders, `m-0` first) and `newMilestoneFile` follow Backlog.md's `src/file-system/operations.ts`
- `Workspace.createMilestone(title, due:)` writes the file through the backend's `create`, in memory
  first; `milestoneFile(id, name)` resolves by id, then name; the edits are `taskMilestoneEdits` /
  `changeMilestoneEdits` (the name and the id lines), and `edit()` adds the title fix for a task
  whose id names a renamed milestone
