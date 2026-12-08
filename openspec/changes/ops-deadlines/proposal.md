# Deadlines: record due dates and see them in one place

Tags: ops, tasks
Status: To Build (2026-12-08); a first version now, in 2026, to be fine-tuned after use.
Backlog: TASK-293 (record), TASK-294 (the Deadlines facet), TASK-295 (set and show a date).

## Why

I gave a task a date, and nothing in Ops will tell me about it. Only milestones have dates, and they
are about groups of changes. What I want is one place that answers "what is coming, and what did I
miss?" across tasks, proposals and milestones.

## What I see

A new entry **Deadlines** in the Tasks sidebar, right under Inbox, with the count of what is overdue
or due within seven days. Its list is everything open that has a date, soonest first, in groups:

    Overdue · Today · Next 7 days · Next 30 days · Later

An empty group is not shown. A row has the kind's icon (task, proposal, milestone), the id, the title
and the date. Enter or a click opens the same detail as elsewhere. With nothing dated, the view says
so and says how to set a date.

Colours follow Linear: red for today and overdue, orange within seven days, grey later. The tooltip
gives the full date and the distance ("in 12 days", "3 days ago").

The same date shows on a task's or proposal's row in the other lists, and in the detail panel, where
a **Due** menu sits with Status, Priority and Milestone: Today, Tomorrow, In a week, End of month, a
date typed as YYYY-MM-DD, and No date.

## How a date is recorded

- a task: `due_date: 'YYYY-MM-DD'` in its front matter, the key milestone files already use
- a proposal: a `Due: YYYY-MM-DD` line beside `Status:` and `Milestone:`
- a milestone: the `due_date` it has today

A date is a day, with no time. A value that is not a date is left in the file as it is, not shown as
a deadline, and does not break the load. Whether Backlog.md keeps `due_date` on a task when its own
tools rewrite the file is not checked.

## Rules

- Done and Dropped tasks, archived proposals and completed milestones are not deadlines.
- A proposal and its task each show their own date; none is inherited.
- "Today" is the machine's local day, and the view is right after midnight without a restart.
- Editing a date changes only that line, and refuses if it changed meanwhile, as other edits do.

## Use cases

```gherkin
Feature: Deadlines in one place

  Scenario: What is coming
    Given a task due tomorrow, a proposal due in three weeks and a dated milestone
    When I open Deadlines
    Then I see them soonest first, in their groups

  Scenario: What I missed
    Given an open task due last week
    When I open Deadlines
    Then it is first, under Overdue, in red
    And the sidebar count includes it

  Scenario: Finished work is gone
    Given an overdue task
    When I set it to Done
    Then it leaves Deadlines and the count drops

  Scenario: Setting a date
    Given a task without a date
    When I choose "In a week" in its Due menu
    Then its file has that due_date and nothing else changed

  Scenario: A bad value
    Given a task with "due_date: next friday"
    When the planning is loaded
    Then it loads, that task is not listed, and its file is untouched
```

**A failure means** a date I rely on is missing or wrong without saying so, which is worse than
having no view; or an edit damages a planning file.

## Not in this change

- reminders or notifications outside the app
- calendar export or sync, times of day, repeating dates
- dates from GitHub or Linear (`ops-github-and-linear`; `task-sources` should get a due field)

## Open questions

- A key for setting a date. Linear uses Shift+D; here D's place on the keyboard also means Right, so
  no key until I pick one.
- Should the Inbox "Needs attention" name overdue items too?

## Sources

Linear's due dates: https://linear.app/docs/due-dates (seen through a search summary; the page could
not be opened directly), and https://linear.app/docs/display-options for ordering.
