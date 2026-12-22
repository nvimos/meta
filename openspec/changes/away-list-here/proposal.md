# away-list-here: `away list .`, and one identity per real folder

Tags: away, cli
Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved);
the real folder and `shown_dir` only since 2026-12-22 (away `3ce41b7`, TASK-380).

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

## Short numbers (user, 2026-12-13; TASK-322)

`away list` prints a number next to each full id: 1 is the most recently added job, 2 the one
before it, and so on. `away run 1` (and `logs`, `cancel`, `resume`) accept the number.

- Numbers follow the add time over all jobs, so they are the same in `list` and `list .`, and a
  filtered list can show gaps.
- They are not stored. Adding or removing a job renumbers, so a number is only good until then;
  the command prints the id and target it resolved to.
- An argument of 1 to 3 digits is a number. A full id always works.

## Review reconciliation (deepseek-v4.1-flash-free, 2026-12-13)

These override the text above where they differ.

- One resolver for every "same folder" test (add, cancel, list, bare, run, tick, store, lock),
  applied when comparing, not only stored once; injectable for tests.
- `add` looks up an existing job by resolved folder, target and vars first and reuses its id.
- Two old records for one folder stay as they are, with a warning in `list`; they share one lock.
- The lock name is derived inside `runlock`; if resolving fails it locks the cleaned name too.
- Resolve before `add` probes the Makefile. `shown_dir` is optional in the record, and an
  `interface-change` entry goes into `progress.md`.
- What a mapped drive resolves to is to be tested, not assumed.

## Home as ~ (user, 2026-12-13; TASK-323)

`away list` prints a job folder under the home directory as `~/...` (`C:/Users/me/ws/x` becomes
`~/ws/x`, the home folder itself `~`). Only whole folder names match, ignoring case. `--json`
keeps full paths.
