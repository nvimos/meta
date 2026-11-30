# Design

## Context

The app reaches Neovim over TCP only (`NvimRpc.connect(host, port)`). Its connect screen can start
Neovim (console, nvim-qt, or detached headless) on the same fixed address, and a detached headless
Neovim outlives the app, hence the "stop every headless nvim" button.

## Decisions

- **Embed over stdio, not a private port.** `nvim --embed` needs no address, cannot collide, has no
  startup race (no polling until the port answers), and dies with its parent. A random TCP port
  would work too, but leaves orphans and needs the poll.
- **Named pipes are out.** `serverstart()` with no argument gives a pipe, but Dart's `Socket` cannot
  open Windows named pipes; `:Ops` stays on TCP with a free port.
- **One RPC class, two transports.** `NvimRpc` takes a byte stream and a sink; `connect` (TCP) and
  `spawn` (child process) are two constructors. Everything above it is unchanged.
- **The embedded Neovim's working directory** is the repo Ops shows, so it is set at spawn time.

## Open questions

- Which repo does an `ops.exe` started from Explorer or a shortcut open: its working directory (often
  the exe's folder), the last repo used, or a picker?
- Two `:Ops` in the same Neovim: a second window on the same Neovim, or bring the first to the front?
- Does any UI state (selection, mode, open file) travel through relay, so that two windows on one
  Neovim still mirror? If so, that is a separate fix.
- Keep the connect screen's launch buttons at all, now that "no address" means "start one"?

## Risks

- Startup: every window pays Neovim's start plus the user's config; not measured yet (TASK-96 wants
  startup under 1 s).
- The user's config may assume a UI (`--embed --headless` has none); errors at startup must reach
  the app, not vanish on stderr.
