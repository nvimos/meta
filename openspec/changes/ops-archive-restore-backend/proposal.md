# a failed archive puts the spec back through the same door that wrote it

Tags: tasks
Status: To Do, for TASK-237.

## Why

Archiving a change when `openspec` is not installed is supposed to be all or nothing. The living spec files gain the change's updates, the folder moves into the archive, and only then is the change marked Done. If a spec write or the move fails before that, the spec files should be as they were before I pressed the button.

The write already goes through the backend: the local folder, or Neovim if that is what I am connected to. The check that the archive folder is free, and the undo that puts the original spec bytes back, do not. They reach around the backend and use a path built on this Windows machine from the planning root, or from the repo root if the planning root was not loaded.

When both doors open the same folder, I never notice. That is a project opened locally on this PC. When they do not, the undo misses. I have `webshop` open through Neovim in WSL. I archive `invoice-schema`. The first spec is written through Neovim, into the WSL files, and into the buffer I have open. The second write fails. Ops writes the old bytes to a Windows path. The buffer I am looking at still has the half-merged spec. The task is not Done, and the folder has not moved, so the screen looks as if nothing happened. Archive again and it merges on top of a file that is no longer the original.

The same miss happens when the planning files live in a folder this process cannot see, even though the backend can.

## The idea

The check and the undo use the same door as the write. The backend, whichever one is connected, is asked whether the archive destination exists, and is asked to read the original spec bytes and to write those exact bytes back, or to delete a spec file the failed attempt created. Ops does not build a Windows path and does not open that path itself.

The order does not change. Specs are merged, then the folder moves, then the change is marked Done. A destination that already exists is still an error, and nothing is written. A failed write or a failed move still returns the error, and the spec bytes are the ones from before the call. A file that did not exist is removed, not rewritten as an empty file. The bytes are the original bytes, including a Windows line ending, not a re-serialized copy. If a buffer is open on that file and has no unsaved edits of its own, it is reloaded, so what I see is what was restored.

The path that calls `openspec archive` is unchanged.

In short: a failed fallback archive undoes itself through the backend that did the write. The file I see, including a buffer in Neovim, is the file that was restored. A local project on this PC still gets the original bytes back.

## Use cases

I am in Ops on `webshop`. The change `invoice-schema` has spec deltas for two capabilities, sidebar and toolbar. `openspec` is not on the path, so Ops uses the fallback. The task is In Progress.

### The second spec write fails, and Neovim has the file open

I am connected to Neovim in WSL. The sidebar spec is open, saved. I press Archive. The sidebar spec is merged through Neovim. The toolbar write fails. Today the sidebar buffer keeps the merged text. With this change the error comes back, the sidebar file and its buffer are the original bytes, the toolbar spec is unchanged, the task is still In Progress, and the change folder has not moved. I can fix the spec and archive again.

### The planning folder is not the repo folder

`.nvimos` names a planning folder outside the repo. The backend reads and writes there. The undo writes there too. It does not write a copy under the repo root on the Windows side.

### The archive folder is already there

`openspec/changes/archive/2026-11-10-invoice-schema` exists. I press Archive. Nothing is written. The error says the destination exists. The check was the backend's, so a folder that exists only where Neovim is, and not on a Windows path Ops guessed, is still noticed.

### The archive succeeds

Both specs merge, the folder moves, the task is Done. This is unchanged.

### `openspec` is installed

Archive still calls `openspec archive`. This change does not touch that path.

## How the backend puts the bytes back

`Workspace._archiveWithoutCli` stops using `dart:io` and a path joined from `tracking.root` or the repo root. It calls the backend:

- `pathExists` on the archive destination, before any write. A file or a directory counts as existing.
- `readBytes` on each spec path before the writes. Missing is null, not an empty file.
- `writeBytes` to put those bytes back. The write is the exact bytes, not lines joined with `\n`.
- `deleteFile` when the snapshot was null, so a spec the failed attempt created is removed. Missing is fine.

`LocalBackend` resolves the path with the same planning root as `setLines` and `move`. `NvimBackend` calls `nvimos.files` in the relay, which resolves the path with the planning folder Neovim is using. A loaded buffer with no unsaved changes is reloaded after `writeBytes`, and wiped after `deleteFile`. A buffer with unsaved changes is refused, as `set_lines` already refuses it, so an edit I have not saved is not thrown away.

The bytes travel as a list of numbers, so the existing message encoding does not have to grow a binary string type.

## Impact

`RepoBackend`, the local backend, the Neovim backend, `nvimos.files` in the relay, and the fallback in `lib/tasks/workspace.dart`. The `openspec` CLI branch is untouched. The order of the fallback is untouched.

## Open questions

None. Exact bytes through the backend is what makes the undo match the file I am looking at. Re-serializing the lines would turn a Windows line ending into a Unix one and fail the check that the file is as it was.
