# away-stacked-help: each extra `h` shows more help

Tags: away, cli
Status: Built on main (checked 2026-12-15 against away v1.0.0-dev-g824e89d; Project Director approved).

## Why

A command that answers `-h` with pages of text is hard to get through. The old main help had
side-by-side columns, printed the General and Options sections twice, and mixed the few commands
used daily with the ones used once.

## What I do and see

I type `away -h` and get just enough to start, on one small screen. It tells me that the `h`
stacks. `away -hh` lists the rest of the commands, `away -hhh` everything. When I only care about
one part, `away schedule -h` opens that section alone, and `away schedule -hh` documents it fully.

## Main help

| Command | Shows |
|---|---|
| `away -h` | usage, the essential commands (add, list, logs, run, cancel), how to get more |
| `away -hh` | all commands of every section, one line each, except shell completion |
| `away -hhh` | every section with its notes, shell completion and the exit codes |

- Every `h`, every `-v` and the word `help` count as one level: `-hhh`, `-hvv`, `-h -vv` and
  `help -vv` are the same. Levels above 3 show level 3. All exit 0.
- No section appears twice, and there are no side-by-side columns.

## Section help

| Command | Shows |
|---|---|
| `away schedule -h`, `away help schedule` | the section's commands and notes |
| `away schedule -hh`, `away help schedule -h` | the section's full documentation |

- A section opens one level deeper than the main help, since the main help was the first level.
- Sections: `schedule`, `state`, `control`, `task`, `contract`, `completion`, `options`. A unique
  prefix works; subcommand names and prefixes win.
- A section name counts only together with a help flag or `help`. `away schedule` alone still
  schedules a make target of that name.

## Command help

- `away completion --help` has its own text, like `logs`, `remove` and `contract` (D47).
- Stacked flags work there too: `away remove -hh` is the same as `away remove -h`.
- A command without its own text names the section that documents it.

## Technical

- `internal/cli/help.go`: one table of sections, each with its level 1, 2 and 3 text. Level 3 of a
  section ends with the `commandHelp` of its commands, so no text is written twice.
- Decision D53 in `progress.md`; `away-spec.md` section 3.

## Tests

Every spelling of a level prints the same text; each level shows nothing from the next one; no
section repeats; `-h` is at most 24 lines; `-hhh` names every subcommand; a section prints alone; a
bare section name goes to `add`.

## Open

- The section names `schedule`, `state`, `control`, `task` and `options` were picked by the
  builder, not by the user.
- Shell completion does not offer the section names or `-hh`/`-hhh`.
- Built directly at the user's request, before this proposal was written, so it has had no
  proposal review, cross-model code review or separate verifier yet.

## Addition: stacked usage forms (TASK-369)

Multi-form usage lines are stacked one form per line, flags in columns,
never joined with ` | `. See TASK-369 for the layout.
