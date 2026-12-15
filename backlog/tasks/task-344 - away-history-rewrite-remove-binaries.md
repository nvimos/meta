---
id: TASK-344
title: "rewrite git history to remove committed binaries (after core stable tag)"
status: To Do
assignee: []
labels:
  - project:away
  - git
  - housekeeping
created_date: '2026-12-15'
milestone: Q1 2027
milestone_id: m-3
dependencies: [TASK-342]
ordinal: 344000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-15

## Description

Remove committed binaries (historical `away.exe`, launcher probes, any other build
artifacts) from git history. This is a history rewrite and must wait until a stable
tag/version exists with core functionality complete, so it can be done once on a
settled history; `*.exe` is ignored from now on so no new binaries are committed.

When the stable tag exists:
1. Tag the stable commit; record the old tip hash and backup branch/tag.
2. Rewrite history to drop tracked binaries (e.g. `git filter-repo --path away.exe
   --invert-paths` plus any other `.exe`/`.dll`/binary paths found by
   `git log --all --numstat`/`git rev-list --objects --all`), preserving tags.
3. Verify `git log --all --stat` has no binaries, working tree equals expected tag
   content, build still reproduces binaries via `make build`.
4. Coordinate with all clones/worktrees (replace/reset them); rewrite is local only
   until Project Director approves; never force-push without explicit instruction.
