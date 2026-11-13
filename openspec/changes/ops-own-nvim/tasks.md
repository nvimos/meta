# Tasks

## 1. Build

- [ ] 1.1 answer the open questions in `design.md`
- [ ] 1.2 `NvimRpc` over any byte stream; `connect` (TCP) and `spawn` (`nvim --embed --headless`)
- [ ] 1.3 no address: spawn in the repo's folder; stderr of a failed start shown with `ErrorPane`
- [ ] 1.4 drop 6666 as the app's default (`main.dart`, `Session`, connect screen hint)
- [ ] 1.5 `plugin/ops.lua`: the served address, else a free port; never 6666 first
- [ ] 1.6 tests: spawn and talk to a real Neovim (`TestNvim`); the child ends when the app's rpc closes
- [ ] 1.7 `PLAN.md` (front end) and `poc-nvim-backend/flutter.md` (vaguely) updated

## 2. Verify

- [ ] 2.1 two `ops.exe` from Explorer: separate state, nothing mirrors
- [ ] 2.2 closing a window leaves no `nvim.exe` behind (Task Manager)
- [ ] 2.3 `:Ops` in two Neovims: two apps, each on its own Neovim
- [ ] 2.4 `ops.exe 127.0.0.1:<port>` attaches to a Neovim started with `--listen`
- [ ] 2.5 startup time of an embedded window, with the user's config
