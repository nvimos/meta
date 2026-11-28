# Tasks

## 1. Build

- [ ] 1.1 `Change.milestone` from a `Milestone:` line in `proposal.md`
- [ ] 1.2 placement: a change with a task follows the task's `milestone:`, one without follows its
  own line; archive date and "Next" stay the fallback
- [ ] 1.3 edits: `taskMilestoneEdit`, `changeMilestoneEdit`; `Workspace.setTaskMilestone`,
  `setChangeMilestone` (to the task when there is one), optimistic, span `tasks.setMilestone`
- [ ] 1.4 a Milestone menu in the task's properties, next to Status and Priority
- [ ] 1.5 the same menu in a change's properties, saying where the value comes from
- [ ] 1.6 "New milestone…": a name field; the new name becomes a planned milestone
- [ ] 1.7 the Milestones view: a right-click menu on a change with "Move to…" entries
- [ ] 1.8 `PLAN.md` describes the assignment

## 2. Verify

- [ ] 2.1 unit tests: placement with and without a task, the `Milestone:` line ignored when there
  is a task, the edits (replace, add, remove) on tasks and proposals
- [ ] 2.2 a widget test picks a milestone from the task's menu and sees the file change
- [ ] 2.3 in the app: plan a task, a proposal without a task, and move a change in the Milestones
  view; the Milestones view follows each at once
