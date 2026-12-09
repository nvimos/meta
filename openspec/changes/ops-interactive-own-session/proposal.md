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

A quiet run in my own session was tried and dropped (2026-12-08): the window off-screen without
focus, AutoHotkey posting the keys to its view (`ControlSend`). Escape, Shift+C and Alt+] got
through, but Alt+1..9 did not switch modes: posted keys don't change the system's keyboard state, so
the app saw a digit without Alt, and every verify case stopped at its first mode switch. Even where it
works, a window that is never active is not what a user gets.

A session of its own gives back the real thing without touching my desktop: the window is active and
the keys are typed, as for a user, but in a desktop nobody looks at.

## What it looks like

- I keep working; `make test-interactive session=1` (name open) runs the cases in a second Windows
  session on this machine and prints the same lines and `out/verify/result-<commit>.json` as today.
- Nothing appears on my screen, my keyboard and clipboard stay mine, and a case that wants the
  foreground gets it there.
- A run on my own desktop (today's `make test-interactive`) still works, for when I'm away from it.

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

## Evidence from 2026-12-09

Two Claude sessions ran `make test-interactive` on one desktop at once, from two checkouts (the
second round of `verify-agent-work`). Each run has its own app, APPDATA and status files, so only the
keyboard and the foreground window were shared, and that was enough:

- a case did not reach its first mode (`focus 'tasks' not reached (status mode='pullRequest'
  focus='shell')`), and a run ended with `ops.exe exited (code -1) before a window`; both passed when
  run alone
- one session also moved the main checkout to another branch while the other worked in it
- the owner at the machine loses the keyboard for the length of every run, several runs in a row

A machine-wide lock now makes a second run wait and say who holds the desktop (TASK-304, on a branch
not merged yet). It only orders the runs; none of the above goes away until the runs have a session
of their own. This is the strongest reason so far to bring the milestone forward.

## Not in scope

- Changing the cases themselves; they stay as they are, the session only changes where they run.
- CI: GitHub's Windows runners have no interactive desktop to type into.
