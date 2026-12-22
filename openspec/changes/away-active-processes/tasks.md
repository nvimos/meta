# away-active-processes tasks

Status: open proposal (Project Director, 2026-12-17). Not approved. Each item
is a Backlog.md task (project:away, milestone release26).
Do not tick a box until the code is tested and committed.

## 1. Build

- [x] 1. Add `away ps` listing active jobs and spawned processes. TASK-395
  Done when: `away ps` shows each running active job and its process tree;
  `away ps -k` prints one kill command per process per platform (Windows
  `taskkill /T /F /PID <pid>`, Linux/macOS `kill <pid>`) with no extra text;
  spec, help, completion and tests cover it.

## 2. Verify

- [x] 2. Run a job that spawns child processes and check `away ps` shows the
  tree; check `away ps -k` output on Windows; check the Unix command lines in
  a unit test.
