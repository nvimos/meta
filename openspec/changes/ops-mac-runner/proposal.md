# ops: a Mac that builds and tests beside the Windows checkout

Tags: ops, tooling, testing, macos
Status: Closed 2026-12-19, not tested: there is no Mac available now (the user, 2026-12-19). Reopen when a Mac is back. (backlog TASK-255)
Milestone: release26
Milestone-Id: m-0

## Why

Ops is built and tested on the Windows machine I work on. A full test run takes minutes, the snappy
checks take the window, and nothing checks that the app still builds and behaves on macOS. A Mac is
on the network (`ssh m1`, Apple silicon, macOS 27, Xcode 27). If it ran the builds and the tests while
I keep working here, the slow checks would stop blocking me, and macOS would get checked on every
change instead of never.

The Mac is borrowed time: it can be reset or swapped for another one at any point. So the setup is not
a one-time job by hand but a script in the repository that builds the whole thing again from nothing.

## What it looks like

- I work in `ws/nvimos-ops` as today.
- `make mac-snappy` pushes my branch's `HEAD` to the Mac and runs the snappy checks there; with
  `dirty=1` it takes my uncommitted changes too, as a temporary commit on a scratch ref (my checkout
  and index stay as they are). The results print in my terminal and are saved to
  `out/mac/<yyyy-mm-dd-HHMM>-<what>.txt`. My window and keyboard stay mine.
- `make mac-test` runs the tests there, `make mac-build` builds the macOS app.
- On a fresh Mac, `make mac-bootstrap` sets it all up; run again, it changes nothing.

## Layout on the Mac

The repositories live under `~/ts`, so a cleanup of them is one folder; the toolchains live in
`~/tools`, so that cleanup doesn't download them again:

- `~/ts/ops.git`: a bare repository, cloned over HTTPS from `https://github.com/nvimos/ops.git` (no
  key on the Mac; the repository is public). `origin` is GitHub; fetching it keeps `main` current.
- `~/ts/ops`: a worktree of `ops.git`, where builds and tests run. It is detached at the commit under
  test, because git refuses a push to a branch some worktree has checked out.
- `~/ts/relay`: the relay, cloned over HTTPS; the tests find a `relay` folder beside the checkout.
- `~/tools/flutter`: the Flutter SDK at the same version as the Windows machine (3.50.0), cloned
  from GitHub; `~/tools/nvim`: Neovim's macOS arm64 release. No Homebrew, nothing system-wide: the
  Mac has neither, and a reset wipes it anyway.

On the Windows side the bare repository is a remote: `git remote add m1 m1:ts/ops.git`. A run pushes
the branch under test there (`git push m1 HEAD:refs/heads/<branch>`), then the Mac checks that commit
out in the worktree.

## The scripts

- `tool/mac/bootstrap.sh`: copied over and run with `ssh m1 'bash -s'`; idempotent, each step checks
  before it acts (folder there, clone there, SDK at the right tag, `flutter precache --macos`, `pub
  get`). It prints one line per step it actually did, like the other tools.
- `tool/mac/run.sh <commit> <what>`: in the worktree, `git checkout --detach <commit>`, `pub get`,
  then `snappy`, `test` or `build`. The exit code is the result.
- Makefile: `mac-bootstrap`, `mac-snappy`, `mac-test`, `mac-build` under a `##@ mac` section;
  `mac_host ?= m1`, `mac_dir ?= ts` (lowercase, overridable in `mk/local.mk`).

## First task: snappy on the Mac

TASK-255: the bootstrap, the remote, and `make mac-snappy` running `test/snappy_tasks_test.dart` and
`test/snappy_files_test.dart` on the Mac. The widget tests need no window, so they run over plain SSH.

TASK-256: stricter snappy budgets on the Mac. It is much faster than the Windows machine, and the
aim is an app that stays snappy on hardware slower than an M1.

Later, each its own task:

- `make mac-test`: the whole suite (Windows-only tests skip, TASK-245)
- `make mac-build`: a macOS app bundle
- `snappy-app` on the Mac: the profile app opens a window, so it needs a logged-in desktop session on
  the Mac; it gets its own baseline (`snappy_app_baseline.macos.json`), since a Mac's frame times
  don't compare with this PC's

## Decisions (2026-12-03)

- milestone release26 (m-0)
- toolchains in `~/tools`, outside `~/ts`
- a run takes `HEAD`; `dirty=1` takes the uncommitted changes too
- results are printed and saved to `out/mac/`
