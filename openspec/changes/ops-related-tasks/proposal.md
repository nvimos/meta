# ops: related tasks

Tags: ops, tasks
Status: Open proposal, not decided, to be thought through later. No backlog task yet.
Milestone: Q1 2027
Milestone-Id: m-3

## Why

Tasks build on one another, but a task can't say so. Today a link is a plain text line in the
description ("Follows TASK-181"), which nothing reads: Ops can't show it, follow it or list what
points back. Backlog.md's own `dependencies:` field means "blocked by", which is not the same thing
as "related to" or "builds on".

## The idea

- in the Tasks mode, a task can be edited more broadly than its status, priority and checkboxes
  today; relating it to other tasks is one part of that
- somewhere on the task (a button, a menu, the place is open) a picker opens: a list of the other
  tasks with a filter, to pick one or more
- the picked tasks show on the task as links that jump to them, and a related task shows the link
  back

## Open questions

- where the link is stored: a front matter key of Ops' own, Backlog.md's `dependencies:`, or text in
  the description that both tools can read
- one kind of link, or a few (related, follows, blocked by)
- whether proposals can be related the same way
- what "edit this task" covers beyond the links
