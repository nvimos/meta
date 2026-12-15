# away-refine-output: command output that is easy to use

Status: Approved, 2026-12-15 (Project Director). Milestone: release26 (m-0).

## Why

Command output should give a good overview at a glance and be easy to use
further: copy a path, grep a line, open a log. Small rough edges add up:
redundant header lines, paths printed elsewhere than the row they belong
to, home directories spelled out in full.

## What

A home for small output refinements across `away` commands. Each one is
its own backlog task naming this change. General rules:

- Each row carries what is needed to act on it (for example the log path).
- Home directory shown as `~` in paths.
- No separate line that repeats what the rows already say.
- Keep the column rules in `CLAUDE.md` (header row, alignment, colour).

## Tasks

- TASK-370: `away logs -l` gets a `path` column; drop the `logs dir:` line.
