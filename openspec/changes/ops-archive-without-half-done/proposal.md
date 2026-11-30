# archiving a change does not mark it Done before the move succeeds

Tags: improve-grok47-nov-28
Status: To Do, for TASK-232.

## Why

Archiving a change is supposed to be one act: the specs gain what the change specified, the change
is Done, and its folder leaves `openspec/changes/` for the archive. When the `openspec` command is
not installed, Ops does that itself, and it does it in that order except the folder move is last.
The status is written first.

If a later step fails, the spec merge or the move, I get an error, and the change is already
marked Done. The specs may be half updated, one capability written and the next not, and the
folder is still in `openspec/changes/`. The change looks finished in the task list and still sits
in the active list. Running archive again is not safe, because Done is already written and some
specs already contain the deltas.

I asked for one outcome. I got a mix, and the error does not put it back.

## The idea

The fallback archive either finishes or leaves the files as they were. The status is not written
to Done until the specs have been merged and the folder has been moved. A failure before that
writes nothing, or writes only to a side that is thrown away. A failure after the move still
reports the error, but it does not leave a Done change sitting in the active folder.

The path that calls the `openspec` command is unchanged. This is only the fallback used when that
command is missing.

In short: if the fallback archive fails, the change is not Done, the specs are as they were, and
the folder has not moved. If it succeeds, all three have happened.

## Use cases

The project is `webshop`. The change `ops-quoted-diff-paths` is active, linked to a task that is
In Progress, and it has spec deltas for two capabilities. The `openspec` command is not on the
path, so Ops uses the fallback.

### The archive succeeds

I press Archive into spec. The two spec files gain the deltas, the task becomes Done, and the
folder appears under `openspec/changes/archive/` with the date prefix. The active list no longer
has it. This is what I get today when every step happens to work, and it stays that.

### The spec merge fails on the second capability

The first capability's spec is written, the second throws. Today the task is already Done, the
first spec is updated, the second is not, and the folder is still active. With this change the
error comes back, the task is still In Progress, both spec files are as they were before I
pressed the button, and the folder has not moved. I can fix the spec and archive again.

### The folder will not move

Both specs would merge, but the archive directory cannot be created, or the move fails because
the destination is already there. The task stays In Progress, the specs are unchanged, and the
folder stays in `openspec/changes/`. The error says the move failed.

### The command is installed

`openspec` is on the path. Archive still calls `openspec archive`, as today. This proposal does
not reimplement that path.

## How the fallback is ordered

`Workspace.archive` in `lib/tasks/workspace.dart`, in the branch where `openspec --version` fails,
calls `setTaskStatus(..., 'Done')` or writes the proposal's Status line, then merges deltas one
capability at a time, then moves the folder. A failure after the status write returns the error
and does not undo the status or the specs already written.

The fallback prepares the merged spec text and the archive destination first. It writes the spec
files and the Done status only after the move can be done, or it writes them and moves in an
order where a failed move restores the spec files and does not write Done. Done is never the
first write. A test runs the fallback against a temp repo whose second spec write fails, and
expects the task status, both spec files, and the change folder to match the bytes from before
the call.

## Impact

The fallback branch of `Workspace.archive` only. The `openspec` CLI branch is left as it is.

## Open questions

None on the outcome. Whether the implementation copies specs to a temp name and renames, or
builds the new text and writes it only after the folder move is known to be possible, is for the
implementer. Both meet the acceptance checks. A destination that already exists stays an error,
not a silent overwrite.
