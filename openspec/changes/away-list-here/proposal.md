# away-list-here: `away list .`, and one identity per real folder

Tags: away, cli
Status: draft, under review (backlog TASK-320, TASK-321). Code: `nvimos-away-team`.

## Why

`away list` shows every project's jobs. And a folder reached through a symlink or junction is
treated as a different folder (`pathutil.Normalize` only cleans the text), so it gets its own jobs
and its own run lock, and two runs can work in one project at once.

## What I do and see

In a project I type `away list .` and see its jobs, in all state groups. If I added a job through
a link, the list shows the link path I used. Adding the same target through another path to the
same folder is the same job, and a second run there is refused while one is running.

## `away list .`

- `.` filters to the current folder; it combines with `-v`, `--json` and a state (`away list . failed`).
- Exact folder, compared by resolved path; subfolders are not included.
- No jobs here: says so, exit 0, creates no state.

## Resolved folders

- At `add`, the folder is resolved (symlinks, junctions, `subst` drives) to its real absolute
  path. That is recorded as the job's `dir` and used for the job id, the duplicate check, the run
  lock and as make's working directory.
- The path the user came by is recorded too (`shown_dir`, a new field in the frozen
  `internal/job`) and is what `list` and messages print.
- Every command that takes a folder or compares with the current one resolves it first.
- Existing jobs are resolved when the store is next written; ids stay as they are.
- If resolving fails (folder gone, share offline), the cleaned path is used.
- One run per real folder at a time (D49, unchanged).

## Technical

- Go's `filepath.EvalSymlinks` does not follow every Windows junction; use
  `GetFinalPathNameByHandle`. A mapped network drive resolves to its UNC path.
- One resolver in `internal/pathutil`; `away-spec.md` and help change in the same commit.

## Tests

A junction and a symlink to one folder: same job id, one lock, `list .` from either; unresolvable
folder; old records.
