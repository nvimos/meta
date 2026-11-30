# Tasks

## 1. Build

- [x] 1.1 `Change.milestone` from a `Milestone:` line in `proposal.md`
- [x] 1.2 placement: a change with a task follows the task's `milestone:`, one without follows its
  own line; archive date and "Next" stay the fallback
- [x] 1.3 edits: `taskMilestoneEdits`, `changeMilestoneEdits`; `Workspace.setTaskMilestone`,
  `setChangeMilestone` (to the task when there is one), optimistic, span `tasks.setMilestone`
- [x] 1.4 a Milestone menu in the task's properties, next to Status and Priority
- [x] 1.5 the same menu in a change's properties, saying where the value comes from (its tooltip)
- [x] 1.6 "New milestone…": a name field; the new name becomes a planned milestone
- [x] 1.7 the Milestones view: a right-click menu on a change with "Move to…" entries
- [x] 1.8 `PLAN.md` describes the assignment
- [x] 1.9 the milestones are Backlog.md milestone files (`backlog/milestones/`, archived =
  completed); root `milestones.md` is not read
- [x] 1.10 "New milestone…" creates a Backlog.md milestone file (name, optional due date) and plans
  the item for it; the menu lists the files not completed and the names in use without a file
- [x] 1.11 a task stores `milestone:` and `milestone_id:`, a proposal `Milestone:` and
  `Milestone-Id:`; read by the id first, the name as fallback; the next edit of a task rewrites a
  stale name
- [x] 1.12 the milestone detail shows the due date, completed state, description and file
- [x] 1.13 a task-less proposal's stale `Milestone:` name is rewritten on the next edit of the
  change (proposal or a box in tasks.md); without `Status:` the milestone lines are a paragraph
  under the title, blank lines not doubled

## 2. Verify

- [x] 2.1 unit tests: placement with and without a task, the `Milestone:` line ignored when there
  is a task, the edits (replace, add, remove) on tasks and proposals (`test/milestone_assign_test.dart`)
- [x] 2.2 a widget test picks a milestone from the task's menu and sees the file change
- [x] 2.4 unit and workspace tests: a milestone file parses, the file name rule and the next id,
  creating one through the workspace, a renamed milestone resolved by id, the id winning when the
  two disagree, a task with only `milestone:`, the stale name rewritten on the next edit
- [x] 2.5 a proposal's stale name rewritten by a box in its tasks.md, reading rewrites nothing; the
  paragraph under the title with and without blank lines around
- [ ] 2.3 in the app: plan a task, a proposal without a task, and move a change in the Milestones
  view; the Milestones view follows each at once
