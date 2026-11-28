# assign tasks and proposals to milestones by hand

Tags: tasks, milestones
Status: To Do, for TASK-226.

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

`milestones.md` stays the list of milestones with their dates. A name picked that is not in it
becomes a planned milestone of its own, as a `milestone:` name not in the file does today, dated
by its name when it reads as one (`2027 Q1`, `2027-03`, `2027`).

## Use cases

**Planning a task.** Mira opens TASK-140 in the Tasks mode. Under Status and Priority there is now
a Milestone line showing "No milestone". She clicks it, picks "2027 Q1" from the list of
milestones, and the line shows it at once. The task file gets `milestone: 2027 Q1`; its change
moves to 2027 Q1 in the Milestones view.

**Planning a proposal without a task.** Mira opens the change `ops-pdf-pages`, which has no task.
Its properties show the same Milestone menu. She picks "New milestone…", types "v1 launch", and
the proposal gets a `Milestone: v1 launch` line under its `Status:` line. "v1 launch" shows up in
the Milestones view as a planned milestone without a date, listed last.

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
