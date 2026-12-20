# Optimized tests (draft)

Tags: testing, ops, performance, maintainability
Status: **Draft — not final.** Needs a second opinion and explicit user decisions before any
backlog tasks are treated as committed work. Name: `ops-optimized-tests`.

**Audience / how to read this.** You are the project owner and director of agents. This file is
**guidance for choosing**, not a ratified policy and not CLAUDE.md law. Industry notes below are
an agent’s reading of public practice (roughly 2023–2026); they can be wrong for Ops. Mark
sections keep / edit / drop before any implementation.

Related notes (also interpretive, not law):

- Ops `doc-wip/readme.2026-12-07.test-optimize.md` — adapted reading of gitcrawl’s test habits
- Ops `doc-wip/readme.2026-12-07.maintain-compress.md` — compress-before-release26 direction
- Sibling draft: `ops-test-interactive-prove-behavior` (reset between interactive cases)

Source inspiration: gitcrawl `plan.md` / `CLAUDE.md` (few-and-fast suites, planted bugs, clarity
over brevity). **Nothing below is copied as mandate.** Each idea must be adapted to Flutter,
dual backends, existing Make targets, and release26 constraints — or rejected.

## Why

Ops already has a large, useful suite (widget, `TestNvim`, parity, snappy, interactive). The risk
before and after release26 is **suite and harness bloat**: more cases that rarely fail, slow
default runs, duplicated fixtures, and “green” tests that would not catch a real break. gitcrawl
cut a ~100 s suite to ~5 s while catching *more* bugs by changing *how* tests are written, not by
dropping product correctness.

This proposal asks whether Ops should adopt a similar **discipline** (suites, lowest-level
checks, prove-the-test-fails, fixture thrift, clarity) without importing Go-specific tooling or
gitcrawl’s wall-clock budget as a hard number.

## What this is not

- Not a rewrite of `make test`.
- Not a commitment to a planted-bug CI harness on day one.
- Not permission to weaken product behavior for faster tests.
- Not a replacement for claude27 (“done means proven”) or for `ops-maintainability` extracts.
- Not user-ratified: every section is a candidate for edit or deletion after review.

---

## What others are doing (research notes, guidance only)

Gathered for orientation. Links are starting points, not endorsements. Prefer Flutter’s own
docs and Ops’s existing Make targets when they disagree with a blog.

### Flutter’s official layering

[Flutter testing overview](https://docs.flutter.dev/testing/overview) still frames the tradeoff
table: unit and widget tests are quick and cheaper to maintain; integration tests give highest
confidence at highest cost and should cover **important** flows, not everything. A well-tested
app has *many* unit/widget tests and *enough* integration tests. That matches the draft idea of
a sharp default suite plus intentional slower lanes (`snappy-app`, `test-interactive`, Mac).

Flutter also notes that `integration_test` **cannot** drive native platform UI (permission
dialogs, notifications, platform views). For that class they point at packages such as
[Patrol](https://pub.dev/packages/patrol). Ops’s live-focus bugs (real HWND / OS focus) sit
**outside** the usual Flutter driver surface — see the sibling interactive proposal.

### Coverage vs “would a bug be caught?”

Industry consensus in recent mutation-testing writeups: **line coverage measures execution, not
assertion strength.** You can delete asserts and still report high coverage.

- [Trail of Bits (2025)](https://blog.trailofbits.com/2025/09/18/use-mutation-testing-to-find-the-bugs-your-tests-dont-catch/): mutate code, rerun tests; “killed” vs “survived” mutants.
- [Fixture study on popular OSS](https://fixture.dev/writing/we-mutation-tested-10-projects): even strong suites miss a measurable slice of realistic planted defects; misses cluster where coverage looks fine.
- [Meta ACH (2024–2025)](https://arxiv.org/html/2501.12862v1): full mutation campaigns are expensive; they generate **few, concern-relevant, currently uncaught** mutants and use those to harden tests (LLM-assisted). Engineers accepted a large share of suggested tests in test-a-thons.

**Implication for Ops (not a decision):** gitcrawl’s “plant a break once, run twice” is the
**lightweight manual end** of the same idea. A full Dart mutation CI is optional later and costly;
the habit of proving a new check fails under a deliberate break is cheap and aligns with
claude27. Prefer behaviour asserts (mode, selection, focus role) over “it ran without throwing.”

### Suite health beyond “more tests”

Recent flaky-test practice (Playwright/CI vendors, Mergify, Aviator, academic “test suite
health” notes) converges on:

- Measure flakiness; don’t only retry until green (retries hide intermittent product bugs too).
- **Quarantine** = still run and report, stop blocking merges; needs **owner, issue, expiry** —
  anonymous permanent quarantine becomes silent deletion.
- Holistic suite health: value, cost, flake, and “tests that never fail under a break” all matter.

Ops already quarantines some cases with reasons (e.g. status_store notes in CLAUDE.md). Guidance:
keep that style; don’t grow unowned skip lists.

### Goldens / screenshots as oracles

Flutter golden tests are useful for **stable visual** components, but practitioners warn they
flake across machines (fonts, DPI, themes) unless the environment is locked down. Semantic /
structured asserts are preferred for **behaviour**. That supports rejecting screenshot-or-agent
oracles for focus/mode bugs (sibling proposal) while keeping `test-widgets` PNGs as **evidence**,
not pass/fail oracles, if that remains the Ops choice.

### How this maps to the draft ideas below

| Draft idea | External echo | Caution for Ops |
|------------|---------------|-----------------|
| Sharp default vs extended suites | Flutter pyramid; “enough” integration | Don’t invent a new suite name if Make targets already express the split |
| Lowest level + one integration path | Official unit → widget → integration | Dual backends need parity at the seam, not only unit purity |
| Plant a break / bugs per second | Mutation testing; Meta “few relevant mutants” | Manual habit first; automated plant harness is a product decision |
| Fixture thrift | Cost column of Flutter table; gitcrawl timings | Snappy fixtures stay large on purpose for *perf* gates — don’t shrink those blindly |
| Quarantine with reason | Industry flake playbooks | Expiry / owner if anything new is quarantined |
| Clarity over brevity | Reviewability; mutation “behaviour asserts” | Matches maintain extract style |

---

## The idea (for discussion)

### 1. Suite roles stay sharp

Keep a short **default** path (targeted files while iterating; `make test` before merge). Put rare,
slow, OS-focus, and cold-profile work in suites that are **off by default** or intentional
(`test-interactive`, `snappy-app`, Mac full, parity refresh). Temporary packs such as
`test-maintain` die after release26 by design.

Open question: do we want an explicit `test-extended` label in Ops, or is the existing split
already enough?

### 2. Lowest level that shows the mistake

Prefer state/unit checks with in-memory or tiny fixtures; then **one** widget/`TestNvim` path that
the pieces work together. Avoid a new full Shell+repo for every field assertion.

### 3. Bugs caught per second

Judge a test by whether a deliberate break fails it quickly, not by case count. Before shrinking
or adding a check, **plant a temporary break** (local edit or throwaway copy), run the test twice,
restore. Formal plant scripts / mutation tooling are optional later; the habit is the point.

### 4. Fixture thrift

Reuse `makeRepo` templates, snappy unpacks, and shared tables. Start with as few files/tasks as
the bug needs; write down why if a case needs a large tree. Lower artificial limits in the default
suite; real limits belong in extended / interactive / Mac. **Exception:** performance fixtures
(`tasks_snappy`, `files_snappy`) stay sized for realism — thrift applies to *correctness* cases.

### 5. Clarity over brevity in tests

Plain Dart, full names, one failure mode per case, messages that state the expected world. Split
thick test files by subject when they hurt review. Move vs change in separate commits when
extracting.

### 6. Measure before speeding tests or product paths

Wall vs work: use existing timeouts, `UiTiming`, snappy. Quiet machine; before/after back to back.
Do not invent cold-cache rituals for everyday UI timings. Do not shortcut product code without a
case that would fail if the shortcut were wrong.

### 7. One fact, one home (tests + product)

Keys, parity answers, interactive status shapes: prefer one generator or saved oracle over
re-asking git/OS every run. Aligns with compress-before-release26; this proposal only cares where
that shrinks **test** surface.

## Use cases (illustrative)

### Mara adds a Changes cursor-move assert

She plants a one-line break so selection does not update, confirms the new unit/widget check fails
in under a second, restores, and keeps a tiny repo — not a second copy of the home-folder fixture.

### Sam reviews a “more coverage” PR

Fifty new combinations that never fail under a planted break get pushed back; two fixed cases that
fail for the right reason stay.

### After release26

`test-maintain` is gone. Default suite time is watched; the slowest files get fixture or fake-time
passes before anyone adds another blanket target.

## Decided (the user, 2026-12-07)

These overrule the ideas above where they differ (section 3 in particular).

- No planting of bugs in everyday work, and never on this computer: it is slow, and planting means
  running tests over and over. At most a planned effort that runs in CI, some day.
- No mutation tool.
- No new time budgets.
- Slow or thick files: measure first, then choose.
- Small files from the splits are not folded back.

## The user's thoughts (2026-12-08)

Newer than the draft sections above, and they overrule them where they differ.

### The goal

- The suite is bloated and too slow. About 14 minutes to test the app is not acceptable.
- How low it can go is not known. On another project it went from 4 minutes to 12 seconds; a gain of
  that order is hoped for here. This names no time budget.
- No sacrifice of quality: the checks stay the same.
- Redundant work is unacceptable, in tests especially. It might pass if the tests ran fast on plenty
  of hardware, which is not the case now.

### How to go about it

- Find out why the tests are slow.
- Reason about each test case as a whole: what is being tested here, can it be done faster, can the
  work shrink while the checks stay the same?
- Ask independent agents that do not carry the context of the session; they give a second opinion.
- Apply the test guidelines already written for efficient tests (read as: `gitcrawl`'s `plan.md` and
  `CLAUDE.md`). Its planting of bugs stays ruled out here, as decided above.

### More test code than code?

The user's thought: there is probably more test code than code, which is not a problem by itself but
is an indication. Counted the same day (Dart lines without blank and comment lines): `lib/` 35,359,
`test/` 24,050 in 181 test files, tools and integration tests 1,371. So there is less test code than
code, and the cost (minutes, repeated work) says more than the line count.

### Abstract the file system and Git

- We test the logic for the most part, not Git. Git is trusted to work.
- A first step to try: put the file system behind an interface and run it in memory in tests, not on
  the real disk. That could save a lot.
- Measure first. No guessing about what is slow; the measurements decide.

A note on reach, from the agent: a Git process reads the real disk, so a file system in memory only
helps where Git is stood in for as well, behind its own interface. What Git really does with our
arguments (file names read as patterns, a merge that refuses to write) shows only with real Git; some
tests would keep it.

### Shared with `ops-maintainability`

The code under test is to be tightened too. That half is recorded there, under the same date.

## Open questions, explained

### Saved parity answers or live Git?

Ops has two backends: one runs Git itself, one asks Neovim (the relay). A parity test checks that
they give the same answer about the same test repository.

- Live (today): every run asks both, then compares.
  - catches a change on either side at once, including a new Git or Neovim version
  - slow: it starts Neovim and several Git processes each time
- Saved answers: the answer is asked once and written to a file in the repository; later runs
  compare one backend with that file.
  - faster, and a change of the answer shows as a diff you can read
  - the file goes stale: if the relay changes and nobody records again, the test stays green while
    the two backends disagree

### What is a quarantine, and why owner and expiry?

A test that fails now and then without a real bug (a flaky test) can be quarantined: it still runs,
but it is allowed to retry or no longer blocks. Ops has one, "two mode states" in
`status_store_test`, which retries twice.

The risk is that it stays that way for good, and a real bug hides behind the retry. The question is
whether each such test must name who looks after it (a backlog task would do) and a date by which
it is fixed or removed.

### Others

- Which slow files first: a measurement is in `doc-wip/readme.2026-12-07.measure.md` (Ops, branch
  `PR-measure`).
- This proposal and `ops-test-interactive-prove-behavior`: same milestone, or one after the other?

## Suggested next step (still draft)

1. User + second reader mark each section keep / edit / drop (including the research table).
2. Only then: thin `tasks.md` and backlog ids, if any work is actually approved.
3. First approved slice should be **policy + one proof** (e.g. document plant-once + speed one
   known-slow test file), not a new framework.

## Out of scope until decided

- Merging backends.
- Screenshot oracles as pass/fail.
- Replacing snappy or interactive with this proposal.
- Mass dart-format or mass test rewrites.
- Full CI mutation-testing product.

## Related backlog task
- TASK-421 (ops tests: silence tap() hit-test warnings unless a test fails).
