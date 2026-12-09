# Verification first, part one: shared rules, a baseline, and the initiative itself

Tags: initiative, process, testing, agents
Status: To Do (backlog TASK-267)
Milestone: Q1 2027
Milestone-Id: m-3
Initiative: verification first (part 1)

## Why

Agents now build faster than I can check. On 2026-12-07 this planning repo had 214 tasks, of which
107 were `Needs Test` and 60 `Done`; the `## Verify` sections held 387 open boxes and 166 ticked
ones. The work of finding out whether something is right has not become cheaper, and it is waiting
on me.

The starting point was a video, "SpaceX Engineer Explains: The New Rules of Building with AI" (Nate
Herk, summarising a talk by Lauren Tan and others, https://www.youtube.com/watch?v=M7DZS0WnrGA).
Its five rules: done means proven; use what was built like a user; the builder does not grade it;
one-way doors get the human attention; every correction becomes a check.

I compared Ops against them the same day. This is more than an Ops matter: the relay, the Neovim
config and this planning repo are built with agents too. It is also too big for one change, so it
becomes an initiative, and this proposal is its first part.

## Where Ops stands (2026-12-07)

The relay, the Neovim config and this repo are in [baseline.md](baseline.md).

Read from the workflows, make targets, local settings and task files; no tests were run. The other
projects have not been looked at.

| Concept                      | Status  | Gap                                        |
|------------------------------|---------|--------------------------------------------|
| Done means proven            | partly  | no stated proof per change                 |
| Use it like a user           | partly  | `make shots` covers Phase 1, no assertions |
| Builder does not grade       | missing | no review in a fresh context               |
| One-way doors                | partly  | no single list                             |
| Corrections become checks    | partly  | many rules are only prose                  |
| Feature map                  | partly  | no short list of features                  |
| Saved verify recipe          | partly  | no verify skill                            |
| Performance holds            | yes     | the app-level run is manual                |
| Release gate                 | yes     | none seen                                  |
| Agent walks each release     | missing |                                            |
| Revert or escape rate        | missing |                                            |
| Judge for subjective taste   | missing | low priority                               |

## Closing the gap (my thoughts, 2026-12-09)

A leaning, from voice, lightly edited:

> Can we do most of what needs testing for release26 the way we did the first five? That is what I am
> leaning towards. It is not perfect, but it is better than checks sitting in the list for weeks or
> months, because I am not going to do them by hand. I will only do things by hand when I have a real
> task in the application, and not before. It is a real gap that we need to close if we want to move
> forward with this application.

## What the first verify run showed (2026-12-09)

An early try of parts 2, 4 and 5 in Ops, ahead of schedule (TASK-298): five open Verify boxes were
turned into scripts that drive the built app with real keys, check what a person would have checked,
and write a report with screenshots. All five held. The cases took about 44 seconds together,
startup not counted. Their results are `results/verify/result-2464a78.json` in `nvimos/ops`.

### The five rules, for this approach

| Rule                      | How well     | Why                                                   |
|---------------------------|--------------|-------------------------------------------------------|
| Done means proven         | largely      | each check named what must hold and what it left out  |
| Use it like a user        | best covered | real app, real keys, screenshots, can be run again    |
| Builder does not grade    | partly       | another agent ran it; builder's side wrote and graded |
| One-way doors             | partly       | losses picked, mostly only the safe answer pressed    |
| Corrections become checks | weakest      | the one fix it led to was left with no lasting check  |

### Observations

- A check pays before it first runs: writing the untrack case showed that the "Drop the staged
  version?" question had no button with the keys, although the builder had reported Cancel as the
  default on every such question.
- Scripts that were only parse-checked are not proven either: on the first real run every case
  stopped at its first `git init`, on a fault in the runner itself.
- "One-off or lasting" was judged by the feature, not by what the check guards. The untrack case was
  called one-off and removed, and with it the only check of that fix. A widget test now holds it
  (`test/losing_files_test.dart`). It has not been seen to fail.
- A Verify box can be wider than what a script does ("the scenarios of case 7"). Ticking it took a
  judgement about what the other tests cover, which is the work the script was meant to save.
- Not reached: the mouse (so merging again after a restart, probably the costliest loss, is untried),
  the Neovim backend, and the buttons that go ahead and overwrite.
- The run takes the keyboard, so it can't run while I work or unattended
  (`ops-interactive-own-session`).
- The three one-off cases were first deleted outright, against the decision below; the rule was not
  looked up when the cleanup was done. They are now in `tool/interactive/archive/`, to be deleted
  after 2027-03-09. The first retirement also shows what part 4 needs: the rule where the one who
  retires a check will read it.

### Recommendations (not decided)

- A check that found a fault, or guards a fix, is lasting. One-off is for a check that only confirms.
  Where a widget test can hold the same thing, prefer it: it runs with the normal tests.
- Write Verify boxes so that one check can close one box: one scenario per box, saying what good
  looks like. This starts when the proposal is written, not when it is tested.
- Say with each check which boxes it closes and what it leaves open, as the report did.
- Before ticking, let a reader who saw neither the code nor the check compare the box with the
  evidence (part 3). It is likely the cheapest next step.
- For a one-way door, drive both answers: the safe one keeps everything, and the other does exactly
  what the question said and no more.
- Count a script as a proof only after it has run for real once.

## The second round: the release26 queue (2026-12-09)

Still ahead of the proposal, the same day. The user asked for the rest of the release26 Verify
boxes to be closed this way, not by hand ("not perfect, but better than sitting in the list").
Ops had 60 open boxes in release26.

### What it closed

| How                                          | Boxes | Proof                                        |
|----------------------------------------------|------:|----------------------------------------------|
| widget tests on real git, some new           |    37 | in `flutter test`, not the real window       |
| second window run (5 cases) and its follow-up |     4 | real window, merged to `main`                |
| window cases written by two agents           |     4 | real window, on branches not merged yet      |
| left open (15)                               |       | feel and reading the report 8; the Mac 2; the mouse 2; planting 1; an agent's choice of file 1; the frame budget, over on one run 1 |

The four data-loss cases (outside the 60) were closed by widget tests. Every note in a task says
which kind of proof closed its box, and a box a check only half covered stays open (the `o` key of
TASK-160 is verified, its button is not).

### What it showed

- Cases written without being run fail in the case, not in the app. Seven new window cases ran for
  the first time: four verified at once, three did not, and all three were the case's mistake. One
  assumed a GUI-subsystem exe, when the build comment says it is a console program on purpose and
  the manifest is what keeps a console away; two went down a Tasks list that opens on an empty
  Inbox with the keys in the list. No app bug came out of them. One wart did, seen on a screenshot:
  the "Could not start" notice carried a Dart error with an engine source path (TASK-302).
- A wrong premise passes every check that is not run: the case parsed, built its fixture and read
  well. Reading why the app is built as it is (the CMake comment) is part of writing a check.
- The agents were told not to take the keyboard and wrote the cases blind. They listed what they
  could not verify (focus labels, key paths, the shim starting), and the list was right: those
  were the places that needed a second try. Asking for that list is cheap and useful.
- One box is not a window case at all: whether an agent asked to update the plan picks the right
  file (TASK-268). Ops never reads the plan, so a window script has nothing to drive, and one that
  played the agent would only check itself. The agent that was asked said so and wrote nothing.
  That is narrower than "no script can answer": a script could start an agent on a copy of the repo
  with a stated change and read which files its diff touches. It costs an agent run each time and
  the answer varies from run to run, so it would be a sample, not one proof. Not built.
- The key sender has no mouse. Two boxes wait on a click (the Open in editor button, the folder
  row); the folder row also ends in Explorer, a side effect nothing here observes.
- The harness is software that needs checking too, and it was checked only by being used. Faults it
  showed in a day: a clean checkout named `-dirty` (the run deleted its own old screenshots before
  asking git); a run of one case deleting every other case's screenshots; the report and the result
  file replaced by each run; no arrow keys; two runs from two checkouts failing each other. Fixed on
  stacked branches (TASK-303, 304, 305); the first two before the second round could use them.
- Collisions are real, not hypothetical: a second Claude session ran its own window tests in the
  main checkout at the same time. Two of my cases failed on a mode not reached or an `ops.exe` that
  exited, and passed alone. That session also moved the main checkout to another branch, and a
  branch name I meant to create was already taken, so a rebase went onto its work by mistake; it was
  put back from the commits. See the evidence note in `ops-interactive-own-session`.
- A box ticked from a branch that is not merged is a different thing from one ticked on `main`. The
  notes say "not merged yet". What it is worth is decided below.
- Where the results go was an accident of the first version: `result-<hash>.json` by the commit,
  the report and the pictures by nothing, so a later run replaced an earlier one, and a run of one
  case replaced the report of the others. A first fix (a run keeps the cases it did not run, TASK-305)
  was the wrong direction, see below.

### Recommendations (not decided)

- Run every new case twice before its result counts: the first run finds the case's mistakes, the
  second is the proof. Fix the case, never the verdict.
- Add the mouse to the key sender (a click at a place or on a named element), to close the boxes
  that wait for one. Another session has done it on `PR-ti4-sonnet` (clicks and drags by accessible
  name), not merged yet; until it lands, a box that mixes a click and a key should be split in two.
- Ask whoever writes a case blind for the list of what they could not verify, and read it first.
- Give a box that no window script can answer (how it feels; which file an agent picks) its own
  kind in `## Verify`, so that it is not counted among the ones a window run will close.
- Give the harness the same treatment as the app: a case that checks the runner (a report that
  keeps its history, a lock that is released when its run is killed) next to the app's cases.
- One run at a time on a machine is now enforced for runners that have the lock; a session of its
  own stays the real answer (`ops-interactive-own-session`).

### Decided (the user, 2026-12-09)

- A box ticked on a branch that is not merged counts as verified, on that branch. A clean merge
  onto its own base keeps it. A merge onto an integration branch is unclear: the check proved the
  code as it stood on its branch, and what the mix does to it is not known. The task note names the
  commit and the branch, so the reader can tell.
- No reruns on an integration branch for now. They are cheap, but they take the keyboard, and no
  visual test is to be run until the user says (the rule that real-window tests are the user's to
  start is on `PR-ti4-sonnet`).
- The results are not clobbered, for now. A run's files end in its number: `report-<n>.md`,
  `result-<commit>-<n>.json`, `<case>-<label>-<n>.png` (`-1`, `-2`, `-3`, before the extension),
  `n` one above the highest in the folder (TASK-306). That replaces the keep-by-case merge of
  TASK-305, which hid the history it was meant to keep. The point at this stage is to gather
  evidence of how this way of verifying proves things, and to decide on it later. Piling up files
  in git is a known cost; how to keep results without it is open.
- Nothing is pushed for now, the planning repo included.

## What an initiative is

The word is Linear's: a long-term effort that groups work across projects. A milestone (here,
`Q1 2027`) says when; an initiative says what it all adds up to, and can outlive several milestones.
Our planning files have milestones and no initiatives.

## Part one: what this change does

- Move the rules out of Ops. They are now in `nvimos-ops/claude27.md` (not committed on
  2026-12-07); they get one shared home that each repo's instructions point to.
- Take the same baseline for the relay, the Neovim config and this repo.
- Record the initiative in the planning files: its goal, its parts, which projects each touches.
  A first idea, not decided: `backlog/initiatives/i-0 - verification-first.md`, shaped like the
  milestone files, with a proposal naming it in an `Initiative:` line as this one does.

## Later parts

Each gets its own proposal when it is taken up. The order is a suggestion.

| Part | What                                                                  | Projects          |
|------|-----------------------------------------------------------------------|-------------------|
| 2    | Sort open Verify boxes: machine or my eyes; automate the first        | all               |
| 3    | A second grader: fresh-context review before a `PR-*` merge           | all               |
| 4    | Proof with each change: a verify skill, evidence, what was not checked| all               |
| 5    | Rules into checks: tests that fail where prose is skipped today       | ops, relay, nvim  |
| 6    | One-way door list: ask or block for each                              | all               |
| 7    | Ops reads and shows initiatives                                       | ops, meta         |
| 8    | Release walk and outcome numbers; judges for taste                    | ops first         |

Part 7 is how initiatives get into the tooling. Part 8 waits until parts 2 to 5 hold.

## Two kinds of checks (my thoughts, 2026-12-07)

Not decided; for parts 2, 4 and 8.

- Repeated checks: what we want checked every time we build. Mechanical tests from the user's seat,
  not only code tests, later part of testing before a release and of releasing.
- One-off checks: they answer one question about one change, then are not run again.
  - Typical case: compare the previous version with the new one, as with the faster Git directory
    crawl.
  - By hand that is checking out the old version, building it, recording what the UI shows, doing
    the same with the new one and comparing: 5 to 10 minutes of my time per feature or proposal,
    which does not scale. An agent should do it.
  - They are committed, run and, once they pass, retired: committed but forgotten.

### Where a retired check goes

- Git history only (where I lean): nothing left on disk that never runs. Risk: the history is
  dropped or rewritten some day.
- An archive folder only: visible without searching the log. Cost: files that never run pile up.
- Middle ground (a good convention): move it to an archive folder, delete it from there after some
  months, and mark the deleting commit with a special tag so the log finds it again.

## Decided (the user, 2026-12-07)

- A retired one-off check stays in the archive folder for 3 months, then is deleted.
- Initiatives live in this repo for now (as lines in proposals and tasks), not in Linear. A view in
  the UI is wanted later: proposal `ops-initiatives`.
- Q1 2027 covers part one only. When part two comes is left open.

## Open questions, explained

### What mark does the deleting commit get?

After 3 months the archived check is deleted. Later you may want it back ("how did we compare the
old and new crawl?"). The mark is what lets you find the deleting commit without remembering file
names. The commit before it still has the file.

| Mark | You find it with | Note |
|---|---|---|
| Git tag, e.g. `retired/crawl-compare` | `git tag -l 'retired/*'` | one tag per deletion; tags are pushed separately |
| Trailer, `Retired-Check: crawl-compare` | `git log --grep Retired-Check` | like the `Task:` lines we already write |
| Hash line, `#retired-check` | `git log --grep '#retired-check'` | like the `#TASK-n` lines |

### Where do the shared rules live?

The rules for checking agent work (done means proven, a second grader, and so on) are in
`CLAUDE27.md` in the Ops repository. An agent working in the relay or the Neovim config never reads
them. Where should the one copy be?

| Home | Who sees it | Cost |
|---|---|---|
| This planning repo, each repo's instructions point to it | agents that have this repo beside theirs | missing in CI and lone checkouts |
| User-level instructions (`~/.claude/CLAUDE.md`) | every project on this computer | not in Git; the Mac and other machines lack it |
| A skill | agents that load it | only read when called for |
| A copy in each repo | always there | copies drift apart |

### Not checked

- Backlog.md and an unknown `initiatives` folder or `Initiative:` line: its source says both are
  left alone (details and sources in `ops-initiatives`, open questions). Not tried by running it,
  and not against the installed version.
