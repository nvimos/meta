# ops: the rail arranged per project

Tags: ops, ui
Status: In Progress (backlog TASK-249)

## Why

The rail's order and its hidden modes are one arrangement for the whole app, saved in the state
file (`modeOrder`, `hiddenModes`; see `ops-rail-order`). Projects differ. One project plans in
OpenSpec and Backlog.md and lives in Tasks; another has neither, and there the Tasks mode is only
noise on the rail. Hiding it there hides it everywhere.

## The idea

A checkbox in Settings, where the rail is arranged: **Track the rail arrangement for this project
separately**.

- off (the default): the rail is the app-wide arrangement, as today
- on: this project gets its own arrangement, keyed by the path of the Active Directory's repository
  in the state file; it starts as a copy of the app-wide one, and from then on dragging, hiding and
  showing modes in this project change only its own arrangement
- opening another project shows that project's own arrangement if it has one, else the app-wide one
- unticking drops the project's own arrangement; the rail falls back to the app-wide one
- **Reset the rail** resets the arrangement the rail is showing (the project's own while the box is
  ticked)

## Use cases

- I open `dotfiles`, which has no planning. In Settings I tick the box, then right-click Tasks on the
  rail and hide it. The rail in `dotfiles` has no Tasks; `nvimos-ops` still has it, in the order I
  left it.
- Back in `dotfiles` tomorrow: the rail is the same as I left it there.
- I untick the box in `dotfiles`: Tasks is back, the rail is the app-wide one again.

## Technical

- `RailState` (`lib/ui/mode_rail.dart`) reads and writes the arrangement through `Prefs`; a project
  arrangement lives in the state file under the repository root (normalised the way the state file's
  other per-repo entries are), with the same repair rules as the app-wide one (`_repair`: names not
  in `Mode.values` dropped, new modes appended, never every mode hidden)
- the shell gives `RailState` the current repository root and switches arrangements when the Active
  Directory moves to another repository
- the checkbox lives in Settings next to **Reset the rail**; its label is part of its tap target, it
  has the pointer cursor and a tooltip (CLAUDE.md, UI code)
- no project (not connected, no repository): only the app-wide arrangement; the box is disabled
