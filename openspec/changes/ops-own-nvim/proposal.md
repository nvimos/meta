# ops own nvim

Status: Open proposal, not decided. Written 2026-11-13; since then Ops started on its own opens a
folder without Neovim, so check what is still wanted.

## Why

Every way into Ops ends at one fixed address, `127.0.0.1:6666`: the app's default (`main.dart`,
`Session`), relay's `DEFAULT_ADDRESS`, and `:Ops`, which takes 6666 when it is free. Two `ops.exe`
started on their own therefore share one Neovim and mirror each other. A second window is meant to
be a second workspace, not a copy of the first. Started on its own, Ops should start a private Neovim
instead of looking for one; started from Neovim (`:Ops`), it keeps attaching to that Neovim.

## What Changes

- `ops.exe` without an address starts its own Neovim: `nvim --embed --headless` with relay loaded,
  msgpack-RPC over the child's stdin/stdout. No port, nothing to collide, and it ends with the app.
- `ops.exe <addr>` and `NVIMOS_ADDR` attach to an existing Neovim over TCP, as now; the connect
  screen only shows when that address does not answer.
- `:Ops` (nvim config, `plugin/ops.lua`) always listens on a free port (`127.0.0.1:0`), or on the
  address the Neovim already serves, and passes it to the app. It no longer tries 6666 first.
- 6666 stays only as relay's `:NvimosServe` default, for attaching by hand.
- **BREAKING** for a habit, not for code: an `ops.exe` started on its own no longer finds a Neovim
  that a user started with `--listen 127.0.0.1:6666`; pass the address instead.

## Impact

- front end: `lib/rpc/client.dart` (a transport over any stream, not only `Socket`), `lib/main.dart`
  and `lib/state/session.dart` (no default address; spawn when none), `lib/state/nvim_launcher.dart`
  (the embed command line; the launch buttons and "stop headless" lose their main use),
  `lib/ui/connect.dart`
- nvim config: `plugin/ops.lua` (free port first)
- relay: none, beyond what an embedded Neovim needs to load it (`set rtp^=`, `runtime plugin/nvimos.lua`,
  as the launcher does now)
- open questions: see `design.md`
