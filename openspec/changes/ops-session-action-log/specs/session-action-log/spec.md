# session-action-log Specification

## Purpose

Make automatic task completion discoverable in the Log for the current Ops session, with a path
back to the task and a way to copy what the session did.

## ADDED Requirements

### Requirement: Auto-Done appears in Log

When Ops moves a task to Done because every build and Verify checkbox is ticked, the Log SHALL
show a new entry for that completion in the current session.

#### Scenario: Last verify box completes the task

- **WHEN** the user ticks the last open Verify checkbox on a task whose build steps are already
  done and whose status is To Do, In Progress or Needs Test
- **THEN** the task status becomes Done
- **AND** the Log gains an entry whose title identifies that task as completed
- **AND** the entry's detail identifies the previous status and that the move was automatic

### Requirement: Detail can reach the task

The completion entry's detail SHALL provide a way to open that task in the Tasks mode (exact
affordance decided in the proposal's open questions: tappable jump preferred).

#### Scenario: Open the completed task from Log

- **WHEN** the user activates the task affordance on a completion entry
- **THEN** Ops shows that task in Tasks
- **AND** navigation back can return to Log when a jump was used

### Requirement: Copy session actions

The Log view SHALL offer a control that copies this session's agreed action lines to the clipboard
(scope and format decided in the proposal's open questions).

#### Scenario: Copy after a completion

- **WHEN** the user activates Copy session after at least one completion entry exists
- **THEN** the clipboard contains a readable line for that completion

### Requirement: Session scope for v1

Unless a later decision says otherwise, completion entries SHALL live only in the running process
and SHALL NOT be required to survive an app restart.

#### Scenario: Restart clears the session log

- **WHEN** the user quits Ops and starts it again
- **THEN** the previous session's completion entries are gone
