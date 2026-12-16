# away-win-task-scheduler: where and how away registers its Windows task

Status: Approved, 2026-12-16 (Project Director). Milestone: release26 (m-0).

## Why

The tick task was registered as `\away-tick-<username>` in the root of the
Task Scheduler Library with `-Hidden`, so it did not show in the Task
Scheduler window. `-Hidden` had no recorded reason; it only hides the task
from the list (no effect on windows or ticks).

## What

- Task path: folder `\nvimos-away-team\<username>\`, task name `away-tick`
  (full: `\nvimos-away-team\<username>\away-tick`).
- No `-Hidden`: the task is visible in Task Scheduler.
- `away enable` / `make install` migrate: register the new path, delete a
  legacy `\away-tick-<username>` (and plain legacy) task. Status, info,
  drift checks and `TaskNames()` read the new path first, legacy second.
- Spec (`away-spec.md` §2, §8 and the settings list) updated to match.

## Done by hand (2026-12-16)

The live task was moved to `\nvimos-away-team\jazzo\away-tick`, not
hidden, enabled; `\away-tick-jazzo` deleted. Until the code lands,
`away enable` would re-create the old name: do not run it.

## Tasks

- TASK-374: new task path, no `-Hidden`, migration, spec.
