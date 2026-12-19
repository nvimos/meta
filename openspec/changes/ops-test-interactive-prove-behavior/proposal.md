# Prove behavior with real keys, without cold starts or screenshots

Tags: testing, ops, interactive, desktop, windows, macos
Status: **Draft — not final.** Research + proposed direction. Builds on `make test-interactive`
already on ops main. Needs second opinion before backlog commitment.
Name: `ops-test-interactive-prove-behavior` (prove the app behaves under real input).

**Audience / how to read this.** You are the project owner and director of agents. This file is
**guidance for choosing**, not a ratified policy. Industry notes are an agent’s reading of public
practice; mark keep / edit / drop. Sibling draft: `ops-optimized-tests`.

## Why

Some bugs only show with a real HWND and OS focus (Directories `gi`, Escape then Alt+[/]).
Widget tests and `make test-widgets` miss them. Screenshot-and-ask-an-agent is expensive and
stochastic. Cold-starting `ops.exe` per case wastes ~7–15 s and fights timeouts.

We already have a thin real-window harness (`tool/interactive/`): one process, AHK keys, a status
JSON from `InteractiveProbe`, per-case 20 s timeout. What is missing is a **deterministic reset**
between cases so history, mode, focus, and prefs do not leak — without killing the process.

## Research: is the current approach brain-dead?

### What the industry uses for Flutter (and adjacent desktop)

| Approach | Real OS keys/focus? | Read state without screenshots? | Fits Ops? |
|----------|---------------------|----------------------------------|-----------|
| **Widget tests** (`flutter test`) | No (fake binding) | Yes (finders) | Already primary; miss live focus bugs |
| **`integration_test` / `flutter drive`** | Partial: Flutter test binding / driver, not Win32/AppKit “user typed Alt+] while focus was dead” | Yes | Good for in-Flutter e2e (`snappy_app`, PDF); **does not prove** bugs.md live-focus class. Flutter docs: package can’t drive native platform UI |
| **Patrol** (Flutter-recommended for native UI) | Native dialogs / permissions on mobile; desktop story differs | Yes | Worth watching; not a drop-in for Windows HWND focus today |
| **Appium Flutter Driver** | Outside process; Flutter-tree oriented | Yes | Heavy; little gain over integration_test for our cases |
| **Appium / UIA desktop drivers** (WinAppDriver era → NovaWindows, WinCore, FlaUI) | Via accessibility tree + SendInput-style input | If the tree exposes controls | **Weak for Flutter Windows** when UIA only shows a coarse pane; WinAppDriver itself is **unmaintained** (last ~2020); successors still need a rich automation tree |
| **Vision / screenshot agents** (AskUI-style, goldens-as-oracle, “agent looks at PNG”) | Yes | No — pixels / OCR | Slow, resolution-sensitive, non-deterministic; fine as **evidence**, poor as **pass/fail** for focus/mode |
| **OS automation helpers** (AHK, AutoIt, AppleScript, SendInput) | Yes | Only if the app exposes state | Industry lists AHK as **helper automation**, not a full test framework — matches Ops’s thin harness |
| **In-app control plane** (VM service `ext.*`, command/status files, test hooks) | N/A (read/reset) | Yes — structured JSON | Normal when the OS tree is thin; **best read/reset channel** once the process is up |

### Extra findings (2024–2026, guidance only)

- **Flutter official:** many unit/widget, enough integration; `integration_test` explicitly does
  not cover native platform UI ([testing overview](https://docs.flutter.dev/testing/overview)).
- **Flutter on Windows + automation:** community reports and engine issues still struggle with
  stable `automationId` / rich UIA for Appium-style locators; a bare **FLUTTERVIEW**-like surface
  is a known pain. That is why Ops’s probe status file is not a hack — it is a **testability
  seam** when the OS tree is insufficient.
- **Desktop tool churn:** WinAppDriver unmaintained; guides push NovaWindows / WinCore / FlaUI.
  Those still assume a usable accessibility tree. Vision-only tools advertise framework-agnostic
  desktop testing **because** tree-based tools fail on canvas-like UIs — at the cost of flake.
- **Input semantics differ:** “set value via accessibility” ≠ “hardware-like key events.” Live
  focus bugs need the latter; accessibility fill can pass while real Alt+] does not.
- **Session reuse:** cold-start per case is widely treated as waste for GUI e2e; reset/isolation
  between cases is the usual design (web: page context; desktop: clear nav/overlays/prefs).
- **Goldens:** useful for locked-down visual regression; brittle across fonts/DPI — reinforces
  structured oracles for behaviour.

**Conclusion (still a judgment call for you):** external keys + an in-app control plane is a
normal pattern for “desktop app that must see real input,” especially Flutter Windows. It is not
brain-dead. What *would* be brain-dead is screenshots-as-oracle, restarting the exe for every
case, or pretending `integration_test` covers OS focus. Heavy Appium stacks are optional later if
UIA improves; they are not required to finish v1 reset.

### What Ops already has (keep)

- One `ops.exe`, many cases in sequence (`run.ps1`) — **already no per-case cold start**.
- AHK v2 for WinActivate + key tokens (foreground lock is why raw `keybd_event` failed from a
  background shell).
- `OPS_INTERACTIVE=1` → `InteractiveProbe` writes `{focus, mode, ms}` — deterministic readback.
- Per-case timeout default **20 s** (measured: `dirs-gi` ~10–13 s, `escape-alt-bracket` ~3 s after
  ready; startup ~7–8 s once).

Gaps: probe is **write-only status**; no reset; no mouse yet; Mac path undefined; no request/response
protocol (runner polls a file).

## The idea

Keep OS-level input. Upgrade the probe into a small **interactive control plane**:

1. **One process for the whole `make test-interactive` run** (already true).
2. **Between cases: `reset`** — app returns to a known session state without exit.
3. **Timeouts** stay mandatory (case budget; waits capped by remaining time).
4. **Oracles** are structured fields (mode, focus label, maybe branch, filter text) — never PNGs.
5. **Input** stays “like a user”: keyboard first; mouse clicks later if a case needs them.

### Reset: not POSIX signals as the primary API

**macOS / Linux:** `kill -USR1` / `SIGUSR1` *can* wake a handler, but Dart’s `ProcessSignal` support
is uneven for custom handlers in GUI embeds, and Flutter’s event loop may not run signal callbacks
the way a CLI does. Signals also carry no payload (hard to say `reset` vs `dump`).

**Windows:** there is **no** portable process signal. `GenerateConsoleCtrlEvent` is for console
Ctrl+C; GUI `ops.exe` is not a good fit. `PostMessage(WM_USER+n)` needs a known HWND and a native
hook. Named events/pipes work but are a second IPC stack.

**Prefer one cross-platform channel already used by Flutter tooling: the VM service**, or a
**command file** next to the status file (works in profile/release without DDS if we want later).

Recommended v1 (matches today’s probe, zero new native code):

| Direction | Mechanism |
|-----------|-----------|
| App → runner | Status JSON file (already): `focus`, `mode`, `seq`, `ready` |
| Runner → app | Command JSON file (new): `{ "op": "reset", "id": N }` |
| App | Polls command file (or `watch` it) when `OPS_INTERACTIVE=1`; runs reset; writes `{ "done": N }` / bumps `seq` in status |

Optional v2: register `registerExtension('ext.ops.interactive', …)` and have the runner call it over
the VM service URI (debug builds already expose this; `make live` logs it). Same ops: `reset`,
`getStatus`. Better latency; needs the runner to discover the WS URL (log scrape or
`--vm-service-port=` fixed).

**What `reset` should clear (session-shaped, not process-shaped):**

- Shown mode → a fixture default (e.g. Pull request or a mode the next case will open).
- Focus → shell / mode entry focus.
- Nav history stack empty.
- Dismiss overlays (tooltips, menus, branch pickers).
- Optional: reopen the same local folder with a clean `Prefs` override already used by the runner
  (temp APPDATA) so branch links / rail order do not accumulate.
- Do **not** dispose the window or reconnect Neovim unless a case asks for `reconnect`.

That is “lose state / lose history / refresh the session,” not “kill and relaunch.”

### Signals as a thin optional wake-up (later)

If file polling feels sluggish, add a wake:

- **Windows:** `PostMessage(hwnd, WM_USER+OPS_INTERACTIVE, …)` from the runner (AHK/PS already has
  the HWND) → Flutter window proc or a small plugin forwards to Dart.
- **macOS:** `kill(pid, SIGUSR1)` *or* distributed notification / Mach port — only if VM service /
  file command proves too slow.

Do not design the protocol around signals; design around **named ops + JSON status**.

## Use cases

### Runner between two cases

1. Case A finishes (Alt+] left us on Add and Ignore).
2. Runner writes `{ "op": "reset", "id": 2 }`.
3. Waits until status `seq >= 2` and `mode` / `focus` match the reset contract (timeout 20 s).
4. Case B starts from the same known surface every time.

### Live focus bug stays a real key test

Reset does not simulate Escape. Case still sends Shift+C, Escape, Escape, Alt+] via AHK and
asserts `mode == addIgnore`. Deterministic string compare on the status file.

### Nothing special

Everyday `make test` / `make test-widgets` unchanged. Interactive suite stays out of CI until
stable. `test-maintain` still temporary until after release26.

## How it looks in the ops tree

- Extend `lib/ui/interactive_probe.dart`: command watcher + `reset()` that talks to `Session` /
  shell (nav clear, mode set, focus restore).
- `tool/interactive/harness.ps1`: `Invoke-InteractiveReset`, wait on `seq`.
- `run.ps1`: after each case (and before the first if needed), reset; keep one process.
- Cases stay dumb: keys + asserts only.
- Mac: same files; swap AHK for `osascript` / `cliclick` / a small Swift helper later — **same
  status/command files** so cases stay portable.

## Decided (the user, 2026-12-07)

- Build it now.
- Soft reset: the running app puts itself back to a known state between cases. No cold start.
- Command and status go through files, until further notice.

## Files or the VM service (for a later look)

Both are ways for the test script to tell the running app "reset" and to read back where it is.

| | Files (chosen for now) | VM service |
|---|---|---|
| How | script writes a command file, app answers in the status file | script calls the app over a socket Flutter opens |
| Builds | any, release too | debug and profile only |
| Setup | two file paths | the script must find the socket address of each run |
| Speed | the app checks the file now and then: a short wait | answers at once |
| Questions | only the fields written to the status file | any question the app registers an answer for |
| Debugging | open the file and read it | needs a client |

Reasons to switch later: the waiting adds up over many cases, or cases need richer answers than a
few status fields.

## Open questions

**Mouse:** needed for some menus; AHK can click by screen coords (fragile) or we expose
semantics hit-test via the control plane later. Keyboard-only cases first.

**Profile/release:** probe must stay behind `OPS_INTERACTIVE=1` so normal builds do nothing.

## Impact

Touches interactive probe, shell/session reset helpers, `tool/interactive/*`. No product UI for
normal users. Related: existing `make test-interactive`, `ops-maintainability` focus tasks,
`claude27.md` (deterministic proof, not computer-use).

## Verdict (guidance, not a ship decision)

The current approach looks **directionally right** against public practice (real keys + structured
readback + one process + timeouts; thin helper automation + in-app seam when UIA is thin). It is
**incomplete** without reset and a request/response control plane. Strong candidates to reject
unless you decide otherwise: screenshot/agent oracles, per-case cold starts, and “integration_test
alone proves OS focus.” Strong candidates to defer: full Appium/FlaUI stacks until Flutter Windows
exposes a richer automation tree — or until a concrete case needs them.

Next: second opinion; keep/edit/drop; then tasks only for what you approve.

## Related backlog task
- TASK-417 (no-flashing-terms): stop transient console windows in the interactive probe scripts.
