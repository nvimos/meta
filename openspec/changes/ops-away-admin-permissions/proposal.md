# ops: away scheduled task and admin permissions

Status: Open proposal, not decided. Nothing is built for it yet.

## Why

`away enable` registers a scheduled task, which needs administrator rights. When the elevation
prompt is declined or times out, the task stays disabled and `away` warns on every run. The user
then has to either find an elevated shell or run `away` in the foreground. The README does not
explain this or the fallback.

## Options

1. Keep requiring admin rights; document the elevated-shell step in the README and the warning.
2. Add a non-elevated fallback that runs the tick loop in a background PowerShell window (no
   scheduled task), with the same `away list`/`away cancel` commands.
3. Split the feature: scheduling needs admin, but a foreground/background run needs none; make
   `away` detect the disabled task and offer to run in the background.
4. Document only, no code change.

## Open questions

- Is the scheduled task worth the admin friction at all?
- Should `away` auto-fall-back to a background process when registration fails?
- How should the README describe the two modes?

## Tasks

- TASK-419: write up the admin-permission behaviour and the fallback options in the README, and
  pick one of the options above (or a hybrid).