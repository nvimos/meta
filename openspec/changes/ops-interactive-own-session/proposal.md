# ops: interactive tests in a Windows session of their own

Tags: ops, testing, interactive, windows
Status: Proposed
Milestone: Q3 2027
Milestone-Id: m-4

## Why

`make test-interactive` drives the real `ops.exe` with real keys, so it proves what a widget test
can't: Windows focus, Alt chords, the accessibility bridge, the runner. Until now it did that by
bringing the window to the front and typing into it. On the machine I work at, that means a window
popping up and the keyboard taken for a few minutes; anything I type meanwhile goes into the test,
and the test's keys can land in my editor.

`hidden=1` (2026-12-08) is the first answer: the window opens off-screen without focus and
AutoHotkey posts the keys to its view (`ControlSend`). It keeps my desktop quiet, but it changes what
is tested. Posted keys don't go through the system's keyboard state, so a modifier chord (Escape then
Alt+], Shift+C) may reach Flutter differently from a real one; the window is never active, so
activation and focus on activation are not what a user gets; and a check that reads the system focus
through UI Automation sees my window, not the app's. A case that passes hidden is good evidence, not
the same proof.

A session of its own gives back the real thing without touching my desktop: the window is active and
the keys are typed, as for a user, but in a desktop nobody looks at.

## What it looks like

- I keep working; `make test-interactive session=1` (name open) runs the cases in a second Windows
  session on this machine and prints the same lines and `out/verify/result-<commit>.json` as today.
- Nothing appears on my screen, my keyboard and clipboard stay mine, and a case that wants the
  foreground gets it there.
- `hidden=1` stays for a quick run; the session run is the one a verify box is ticked from.

## Options to weigh

- **A second local user over RDP loopback** (a dedicated local account, `mstsc` to `127.0.0.2` or a
  headless RDP client): a full interactive session with its own input desktop. Needs a Windows edition
  that allows a second session at once (Home does not, out of the box), a password for the account,
  and a way to start the run in it (a scheduled task "run only when the user is logged on").
- **Windows Sandbox**: a throwaway desktop with its own input, started from a `.wsb` file that maps the
  build folder read-only and a results folder. Needs Pro or higher; Flutter's debug build and git have
  to be in it (mapped or installed per start); slow to start.
- **A Hyper-V or other VM**: the most isolated and the slowest to set up and keep current; closest to
  the CI story if a Windows runner with a desktop ever comes.
- **Not chosen: a second desktop (`CreateDesktop`) in my session.** Input only goes to the desktop that
  is switched to, so typing there means switching my screen away.

## Open questions

- Which of these does this machine's Windows edition allow? (Home rules out the Sandbox and a second
  concurrent RDP session without extra steps.)
- How do results come back: the shared `out/verify` folder of the checkout, or a copy afterwards?
- Does the Mac runner's pattern (`make mac-test`: push, run elsewhere, print and save the output) fit
  well enough to reuse its shape?

## Not in scope

- Changing the cases themselves; they stay as they are, the session only changes where they run.
- CI: GitHub's Windows runners have no interactive desktop to type into.
