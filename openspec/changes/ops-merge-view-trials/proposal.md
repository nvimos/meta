# Trying the merge view on conflicts made on purpose

Tags: ops, merge, verify
Status: Proposed (2026-12-10). Not started; the user sets it off later.
Backlog: TASK-310. Builds on `ops-merge-view` (TASK-309), `ops-merge-finish-split` (TASK-308) and
`verify-agent-work` (lasting and one-off checks).

## Why

The merge view (three panes, take both, safe auto-resolve, Mergiraf suggestions, Open in Meld) was
built in one go by agents and has never met a real conflict: analyze is clean and one unit test
passes, nothing more. The user found the first version "slightly better, but it needs a lot of
work". Real merges of our own branches no longer conflict (they were brought up to date), so there
is nothing to try it on. Conflicts have to be made.

## The idea

An agent builds throwaway repositories with conflicts on purpose, drives Ops' merge flow on them
the way a user would, and also runs the same conflicts through Meld and Mergiraf, to learn how each
behaves. What it finds becomes tasks; it fixes them, then tries again, until a round finds nothing
new. Every fix leaves a lasting check behind, so the conflict kinds stay covered.

### 1. The conflict fixtures

A script (`tool/merge_fixtures.dart`, beside the snappy fixtures) writes a set of small repositories
into a temp folder, each a `main` and a feature branch that conflict in one known way:

- both sides change the same line (`interactiveProbeVersion = 4` against `= 2`)
- both sides add at the same spot (two getters, two imports, two table rows)
- one side changes a line, the other deletes it
- neighbouring changes that diff3 groups into one conflict (the case the unit test met)
- a file renamed on one side and edited on the other
- a file deleted on one side and edited on the other
- whitespace and line-ending only differences (CRLF against LF)
- a conflict in Dart, in Markdown, in YAML and JSON (Mergiraf knows some, not all)
- a big file with a few conflicts far apart (`]c` / `[c`, scrolling)
- several conflicted files, some safe chunks, some not (auto commit)
- a base that moves while the merge waits (Merge into base, its rebase)
- the head checked out in another worktree (Back into head refuses)

Each fixture also records the expected result, written by hand, so a run can say right or wrong.
The fixtures clean up after themselves (`keepForCleanup` for tests; the script deletes its folder).

### 2. The rounds

Each round, for each fixture:

1. merge it in Ops (local mode): the conflict view opens; take sides, take both, edit the result,
   accept a Mergiraf suggestion, commit, merge into base, back into head
2. run the same conflict through Meld (Open in Meld) and through `mergiraf merge` alone, and look
   at what each makes of it
3. compare Ops' result with the expected one and with Meld's and Mergiraf's
4. note what was wrong, awkward, slow or unclear: a task per finding (`ops-merge-view` follow-ups),
   then fix it, then run the round again

How Ops is driven:
- the state and the backend directly (unit and widget tests over the fixture repos): what can run
  unattended, on every build
- the real window (`tool/interactive` verify cases): the parts only a window shows (the panes, the
  bands, the keys, Meld starting). Those take the user's screen and keyboard, so they run only when
  the user starts them, or on a runner with its own desktop (`ops-interactive-own-session`)
- Meld through its window: a screenshot of the Meld window (`PrintWindow`) shows what it did; Meld's
  own result file says what it wrote

### 3. What stays

- the fixtures script and its expected results
- a lasting test per conflict kind over the state and backend (`test/merge_view_*_test.dart`)
- the verify cases that need the window, lasting or one-off as `verify-agent-work` says, with their
  results recorded in TASK-310 and the follow-up tasks
- a short findings list in this change: how Meld and Mergiraf handled each kind, and what Ops took
  from them

## Use cases

- **The agent at work**: it builds the fixtures, merges "both add a getter", sees the view mark it a
  conflict where Mergiraf would keep both, files a task ("offer Mergiraf's both as the first
  choice"), fixes it, reruns: the band now shows the suggestion first.
- **The user later**: runs the fixtures script, opens one fixture in Ops, and tries the merge view
  on a known conflict with a known right answer, instead of waiting for a real one.

## Decided (the user, 2026-12-10)

- **The real window**: when the trials run, the agent may drive the real window, Meld and the
  keyboard on this desktop; the user steps away from the computer meanwhile. This is the user's
  permission for this change, asked for in the request, as CLAUDE.md requires.
- **Fixes go in at once**: each round's fixes are committed as they are made, in one Ops worktree
  of its own (a `PR-` branch), not shown first.
- **Meld's behaviour**: a Markdown file with screenshots next to these proposal files
  (`meld-findings.md` and its pictures, in this change folder). The user reads it, or its rendered
  form, later. Before anything is committed the screenshots become ASCII art: no images are
  committed to either repository. While the work goes on, the worktrees may hold the pictures
  (uncommitted).

- **The pictures**: the agent turns them into ASCII art at the end of the trials and deletes the
  originals.
- **How long**: the trials run for one to two hours, about 15 to 20 percent of the user's weekly
  usage; rounds stop when that is spent or a round finds nothing new, whichever comes first.

## OpenCode with DeepSeek as a second grader (agreed by the user, 2026-12-10)

OpenCode 2.3 is installed (`%APPDATA%\npm\opencode.cmd`, not on the shell's `PATH`) with a DeepSeek
model. It runs one task without a window: `opencode run -m <provider/model> --format json
--archived --title <name> "<prompt>"` (`--auto` approves its tool use). The agent can start it from
its shell in the background and read its answer.

Where it helps (the agent's proposal):
- **an independent second grader** (`CLAUDE27.md`): after each fix, DeepSeek gets the fixture, the
  hand-written expected result, Ops' result and the diff of the fix, and says whether the fix is
  right and what it missed; a different model misses different things
- **writing expected results**: DeepSeek writes its own expected result for each fixture before it
  sees Ops' answer; where it and the hand-written one differ, the fixture is ambiguous and gets a
  look
- **reading Meld's and Mergiraf's output** for the findings file, in bulk

Where it does not:
- driving the real window: one driver at a time
- committing to the trial branch: it reports, the agent applies. DeepSeek's earlier branches
  re-encoded the README on every merge (210 KB of garbled text, fixed 2026-12-10, Ops `8e53864`);
  whatever it writes is checked for encoding before it is used
- if it edits files, it does so in a worktree of its own (`--worktree`)

Decided (the user, 2026-12-10): OpenCode's configured default model (DeepSeek) is used as it is.

### Mistral Vibe as the adversary (agreed by the user, 2026-12-10)

Mistral Vibe 3.1 is installed (`~\.local\bin\vibe.exe`). It runs one task without a window:
`vibe -p "<prompt>" --output json --workdir <dir> --max-turns <n> --max-price <cost>` (the last two
cap a run). Its role differs from DeepSeek's, so the two do not repeat each other:
- **the adversary**: after each round it gets the list of fixtures and what was found, and proposes
  conflicts that would break the merge view next (encodings, huge hunks, binary files, conflicts
  inside a conflict marker's text, a file with no final newline); the agent turns the good ones
  into fixtures for the next round
- it works in a scratch folder of its own (`--workdir`), never in the trial worktree

### Results apart per branch and helper

Verify runs write into `results/verify/<tag>/` (`ops-agent-workflow`): the trial branch gets its own
folder by its name, and a run made for or by a helper sets `VERIFY_TAG` (`trials-deepseek`,
`trials-vibe`). New cases carry a `label` and are listed by `list_cases.ps1`; no shared table is
edited, so the trial branch merges without conflicts in `results/` or the README.

### When a helper stops

OpenCode and Vibe run on their own token budgets. When one runs out, fails or does not answer in
time, the agent goes on alone: it grades the fixes itself and writes the next fixtures itself, and
notes in the findings which rounds had no second grader or adversary.
