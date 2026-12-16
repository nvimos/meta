# auto merge: proposals built, verified and merged unattended

Tags: harness, agents, git, testing
Status: Open proposal, not decided, not to be implemented yet. Mostly research (2026-11-30); the
questions at the end are for a later round. There is no backlog task yet; one gets made if we go ahead.
Milestone: harness
Milestone-Id: m-1

## Why

My main workflow is to write proposals. I sit with an agent, say what I want, and go through rounds
of questions until the proposal says it. That part needs me. Much of what comes after may not:
building it, running the tests, trying the app, rebasing and merging.

That work can also run when it is cheap: in DeepSeek's off-peak hours, or at night when a
subscription has tokens left. So I want to hand over finished proposals and come back to merged
work, or to a clear reason why something wasn't merged.

Other people have been building harnesses for agents for a while. This proposal collects what they
do and what could be used here. What exactly to build is still open.

## The idea

Two parts, with pull requests between them. A pull request here is a local `PR-<slug>` branch.

1. **Build**: at set times, or when there are tokens to spare, agents take proposals that are ready
   and make a pull request from each.
2. **Verify and merge**: other agents take the pull requests, make the changes still needed, run the
   automated, integration and user tests (using the app as a user would), and merge what passes.

Writing proposals and answering questions stays with me, before the first part starts.

### Where it lives

Probably not in Ops, but in a project of its own called **the cube**, to keep the Star Trek names.
The cube is where pull requests get built, verified and merged back.

Suggested, not decided: a separate project. Ops is a desktop app for reading and reviewing; the
cube has to keep running with Ops closed, work on other repositories, and test and restart Ops
itself. Ops could later show the cube's queue and results, and perhaps have a pause button.

## Use cases

Invented examples, to make the questions easier to answer.

**A quiet night.** Mira finishes `invoice-export` in the evening and marks it ready. The cube builds
it, and a second agent exports an invoice in the app. Everything passes, so it is merged. In the
morning Mira sees what was built, what was checked, what it cost, and the merge commit.

**Two that don't fit together.** `invoice-export` and `invoice-rename` each pass on their own. The
first is merged. The second merges without a conflict but still calls the old function name, so the
tests of the combined code fail. The second isn't merged; an agent gets one try at fixing it.

**A question nobody answered.** `csv-import` doesn't say what to do with duplicates. The agent
doesn't guess: it writes the question down, the proposal goes back to Mira, and the cube takes the
next one.

**Out of tokens.** The limit is reached halfway through a build. The finished work stays on its
branch with notes, and the next run continues from there. Nothing half-built is merged.

## What others do

Read on 2026-11-30. "Read" means the source itself was read, in full unless it says otherwise.
"Search only" means search excerpts or summaries of them: check the source before relying on it.
Companies' results are their own claims.

### Getting work to agents

- **OpenAI Symphony** (read in part, the rest from a summary): a draft spec for a service that
  polls an issue tracker and runs an agent per issue
  - each issue has its own workspace; a limit on parallel agents, retries with growing pauses, and
    agents that go silent are stopped
  - there is no database: after a restart it works from the tracker and the files on disk
  - the repository's `WORKFLOW.md` holds the prompt and settings
  - the spec leaves merging to each team's workflow. The blog describes agents that watch CI,
    rebase, resolve conflicts and retry flaky checks. A run may also end at human review
  - to borrow: proposals as the queue, recovery from files, and the idea of a spec first
- **Ralph loop**, Geoffrey Huntley (search only): the same prompt in a loop, with a fresh context
  each round. It picks one task from a plan, and tests, linters and builds reject bad work
  - to borrow: small steps, fresh contexts, and checks that can say no
- **Cursor** (search only): agents coordinating as equals through locks became a bottleneck.
  Separate planners, workers and a judge worked better
  - to borrow: separate roles; workers don't coordinate with each other

### Building and checking

- **Stripe Minions** (read): over 1,300 pull requests a week with no human-written code, reviewed
  by people. The posts describe no automatic merge
  - "blueprints" mix fixed steps in code (lint, push) with agent steps (implement, fix CI failures)
  - quick local checks first, then at most two CI runs; after that a person takes over
  - each run has its own machine, without production access or open internet, and a small set of
    tools. That isolation is why it can run without permission prompts
  - to borrow: code decides the order and what may merge, agents do the open-ended work; a small
    limit on retries
- **Anthropic's harness posts** (read): agents rate their own work too well, so a separate agent
  evaluates it
  - builder and evaluator agreed on what "done" means before the code was written
  - the evaluator used the running app through Playwright and found real bugs, but also approved
    problems it had found and tested too shallowly. It took several rounds of tuning
  - the earlier post keeps progress notes, git history and a list of features that all start as
    failing. Agents may only change whether each one passes
  - cost: one game took 20 minutes and $9 with one agent, 6 hours and $200 with the harness, but the
    single agent's game didn't work. A later run with a simpler harness took 3 h 50 min and $124.70
  - newer models made some parts unnecessary; the author removed parts one at a time to see which
    still mattered
  - to borrow: acceptance checks before code, a separate evaluator, a check of the evaluator against
    my own judgment, and as few parts as possible
- **StrongDM's software factory** (search only): people neither write nor review the code. User
  scenarios are kept where the building agents can't see them, outside services are replaced by
  copies of their behaviour, and the result is scored for satisfaction. A critique from Stanford Law
  points out that AI then judges AI
  - to borrow: hidden scenarios. Not a score from a model as the only thing that decides a merge
- **Gaming the tests** (search only): studies found agents that hardcoded results or edited tests,
  and patches that passed the visible tests but failed hidden ones
  - to borrow: changes to existing tests, CI or the cube's own rules need a closer look, and an
    agent can't change the checks that judge it. Protected tests alone aren't enough: code can
    still be written just to pass them

### Merging

- **Merge queues** such as Bors (search only): test the exact combination that will become `main`,
  and move `main` only if it passes. To save time, some test several pull requests together and
  split the group to find the one that fails
  - to borrow: one at a time at first, groups only if waiting becomes a problem
- **Gas Town** (README and two design documents read; its Refinery document wasn't found): the
  closest to the cube. Workers never push to `main`; a role called the Refinery owns a Bors-style
  queue
  - its scheduler limits parallel workers and stops trying an item after three failures
  - the README describes batching and splitting, but the architecture document lists them as
    unfinished. One of the two may be out of date; what I read doesn't cover merge conflicts
  - MIT licence. Its full tmux-based setup needs WSL or another Linux on Windows
  - to borrow: one owner of merging, and the failure limit. Try it before building our own?
- **Conflicts** (search only): one study found conflicts in 27.67 % of agent pull requests. Another
  found 19.8 % in its same-agent scenarios and 41.7 % across agents. The methods differ, so these
  aren't a forecast for us. They cover text conflicts, not code that merges cleanly and then breaks
  - a third study found 47.3 % of its conflicts even though the agents had written different files
  - to borrow: checking which files overlap helps, but the combined result still has to be tested
- **Existing tools** (search only): Agent Orchestrator sends CI failures, review comments and
  conflicts back to the agent that owns the pull request. Parallel Code goes from a task board to a
  merge that needs approval. Conductor runs agents side by side on a Mac. Not tried or compared yet

## What this means here

### What exists already

- `plan-auto-todo` ranks the proposals, asks its questions first, then builds. It also has rules for
  token use: the weekly quota resets on Tuesday, and it stops at 95 % except in the run just before
  the reset
- `prish` turns a Claude worktree's branch into a `PR-*` branch, and `prish-merge` rebases and
  merges those. Neither runs tests, so `prish-merge` is not yet a merge queue
- `ops-commit-task-marks` is about naming the task and proposal in each commit, and
  `merge-beside-checkout` about merging without touching my checkout. The cube needs both
- a worked example, done by hand with agents: the big merge of about 20 `PR-*` branches into Ops'
  `main` on 2026-12-08, with its plan (inventory, merge order in phases, dry runs, notes per
  branch, commands) and the status board the agents kept while they worked
  ([example-big-merge-2026-12-08.md](example-big-merge-2026-12-08.md)). It shows the steps the
  cube would take over, and where they needed judgment
- Ops has unit, widget and Neovim tests, integration tests that run the Windows app (PDF preview
  and `make snappy-app`), and a GitHub test workflow. Hands-on checks are under `## Verify`

### What has to be solved first

- **Tests we can trust.** In Ops' notes, one test fails on `main` because it reads the real
  `nvimos-meta`, and others are flaky. Requiring every test to pass would block good work, and
  ignoring failures in general would let bugs in. First make them reliable, or keep a short list of
  known failures with an end date for each. The full suite takes 7-8 minutes, so test time limits
  how much can be merged in a night
- **A fixed version of the proposal.** Many proposals in `nvimos-meta` aren't committed, so a new
  worktree doesn't have them, and they can change during a build. Ready should mean a specific
  commit, and the pull request should name it
- **Task numbers.** Two tasks are called TASK-234. Agents that work in parallel can't each pick the
  next number on their own; something has to hand them out
- **Isolation on Windows.** Claude Code's built-in sandbox doesn't work on native Windows. It does
  in WSL2, but sandboxed commands there can't start Windows programs, and Ops needs a Windows build
  (the sandbox facts are search only). A git worktree keeps files apart but is not a security
  boundary. This PC has Windows 11 Home, which doesn't include Windows Sandbox or Hyper-V. Options
  are another Windows machine, a Windows VM, or a Windows CI runner
- **User tests of a Windows app.** Playwright is for browsers, and Patrol doesn't support Windows.
  Flutter's `integration_test` works for Ops, but can't control native Windows dialogs. Tools that
  let an agent control a Flutter app exist but haven't been tried here (all but the Ops tests are
  search only). A test that opens the app needs a desktop session and may take the focus from me. It
  must also use test repositories and settings, never mine

### When it is cheap

- **DeepSeek** (official pricing page read): off-peak is half the peak price. Peak is 01:00-04:00 and
  06:00-10:00 UTC, Monday to Friday, except Chinese public holidays. In Norway:

  | Weekday peak | Winter (UTC+1)           | Summer (UTC+2)           |
  |--------------|--------------------------|--------------------------|
  | First        | 02:00-05:00              | 03:00-06:00              |
  | Second       | 07:00-11:00              | 08:00-12:00              |

  - so a weekday night is only partly off-peak. The longest stretch runs from late morning (11:00 in
    winter) until 02:00 (03:00 in summer), and weekends are off-peak all day by the UTC calendar
  - store the hours in UTC and check the official page now and then: prices can change. It doesn't
    say whether a request that crosses into peak is billed by its start or its end, so stop early
  - no batch discount is listed. The API accepts Anthropic's format, and the docs link to a Claude
    Code setup (that page wasn't read, and the setup hasn't been tried)
- **Claude** (support page dated 2026-10-30 and Claude Code's legal page read):
  - with a subscription login, `claude -p` and the Agent SDK use the subscription's limits. A
    planned change to that is paused, so it may come back
  - Max, Ultra and Team plans also have monthly API credits, which need an API key
  - the advertised limits assume "ordinary, individual usage". Neither page says whether scheduled,
    unattended runs count as that, so check before relying on it
  - products and services for others should use API keys, and third-party developers may not route
    their users' requests through subscription logins. That matters if other people use the cube
- Other subscriptions haven't been checked. Each needs its own look at limits and rules, and a
  reliable way to read what is left

A cheap token isn't always a cheap result: repairs, test time and my review count too. Compare the
cost per pull request that was merged and stayed merged, not per token.

## A possible first version

A starting point for the questions, not a decision. A small program controls the order and the
merging; the agents can't skip its steps.

```
ready -> building -> pull request -> verifying -> merging -> merged
            |                           |            |
            +-- question / failed ------+------------+--> back to me
```

1. **Ready**: I approve one committed version of a proposal that has acceptance checks and no open
   questions. The cube never approves one itself.
2. **Build**: if there is time and budget, one agent builds it in its own workspace and makes a
   `PR-*` branch. Progress notes let another run continue.
3. **Verify**: quick checks first, then the tests. A different agent with a fresh context compares
   the result with the proposal and uses the app. It can reject a pull request, but its approval
   can't outweigh a failed test.
4. **Merge**: one at a time, the pull request is combined with the latest `main` in a separate
   workspace, and that exact result is tested. If it passes and `main` hasn't moved, it becomes
   `main`. If `main` has moved, the cube combines and tests again.
5. **Report**: what was merged and what wasn't, and why, with test results, screenshots, cost,
   model, and the proposal's version.

Limits in every version: no pushing, releasing or deleting of anything the cube didn't make, no
merging in my checkout, limits on time, cost and retries, and a way to stop everything. Text from
outside (web pages, issues, dependencies) is never treated as instructions, and agents don't get
credentials they don't need.

It could grow in steps, each judged before the next:

1. It only reports what it would pick, when, and why.
2. It builds one proposal and makes a pull request; I review and merge.
3. It also tests the combined result and recommends whether to merge; I compare that with my own
   judgment.
4. It merges low-risk changes in one repository by itself.
5. Only then: more kinds of changes, parallel builds, more repositories, or groups in the queue.

Before building any of it, try one or two existing tools on a throwaway repository, and compare them
with a small script around the skills we have.

## Direction (Project Director, 2026-12-16)

- Goal confirmed: automated from approved proposal to merge. Clicking "merge"
  after a glance at a summary adds nothing; reading a report is enough.
- Per harness instance: a strict (production) instance does not auto-merge; a
  loose one does. The accept gate's actor is configuration: a human, a trusted
  agent, or automatic (`agent-harness` "Direction", TASK-391).
- The states up to `accepted`: `harness-state-machine`.

## Open (for the user, later)

For a later round. "Suggested" marks a starting point, not a decision.

### Scope and home

1. What should exist on January 20: the research and a decision, pull requests built overnight, or
   automatic merging? Suggested: steps 1 and 2 working, and step 3 being tried.
2. Is the cube its own project, part of Ops, or a set of skills? Suggested: its own project.
3. Is "the cube" also the name of the repository and the command? Other software is called Cube too.
4. Does the cube do both building and merging, or only what happens after a pull request exists?
5. Which repository is first: Ops, relay, or a small one where mistakes cost less?
6. Is it only for me, or should others be able to use it one day?
7. Should we use an existing tool, build on one, or write our own? What would rule a tool out?
8. If we write our own, in which language: Dart, Go, Python, PowerShell or something else?
9. What should Ops show: nothing, the results, the live queue, or controls as well?

### Proposals

10. How do I mark a proposal as ready: a status, a field, a commit, or a button in Ops?
11. Does each proposal need acceptance checks that a machine can run? Who writes them, and do I
    approve them?
12. If a question comes up during a build, should the agent always stop, or may it choose the
    suggested answer for small, reversible things? What counts as small?
13. If I edit a proposal during its build, does the build stop, finish the old version, or start
    again?
14. Who splits a large proposal into pull requests, and may they be stacked?
15. What sets the order: milestone, priority, size, cost, age, or my own order? How are
    dependencies between proposals written down?
16. May the cube update task statuses, tick boxes and archive proposals? Does a merged feature stay
    `Needs Test` until I have tried it?
17. What hands out task numbers when several agents create tasks?
18. How does a change that needs commits in both Ops and relay get merged, so neither is left half
    done?

### When it runs, and cost

19. Should it run at fixed times, when tokens are left, when I start it, or a mix?
20. Which subscriptions and API accounts may it use, and in which order?
21. How much of each subscription should be kept for my own work? Do the Tuesday reset and 95 %
    rules from `plan-auto-todo` apply here too?
22. May it spend money on APIs when a subscription runs out? What is the limit per pull request,
    night and month?
23. If it can't tell how much is left, does it stop or use a fixed budget?
24. Should DeepSeek work wait for off-peak hours, or may urgent work run at full price?
25. What happens to a job that is still running when peak hours start?
26. Which model does each job: building, reviewing, testing, resolving conflicts? Should the
    reviewer be from a different company than the builder?
27. Which code and data may be sent to which provider? Are any repositories off limits?
28. Does it run on this PC, another PC, a VM or a server? May it wake the PC, and what should it do
    when I start using the PC?
29. How many agents may work at once? Suggested: one at first.

### Testing and review

30. Which checks must pass before a merge: analysis, related tests, the full suite, integration
    tests, performance checks (`make snappy`, `make snappy-app`), user tests?
31. Do we fix the failing and flaky tests first, or keep a list of known failures? Who may change
    that list, and when does an entry expire?
32. May a failed test be run again? If it then passes, is that a pass, or flaky and in need of a
    look?
33. What does "user test" mean to you: scripted steps, an agent exploring the app, checks by you, or
    all of them?
34. Should an agent's user test be able to block a merge, or only add notes at first?
35. Which `## Verify` checks can an agent do, and which always need you (look, feel, speed)?
36. Should some scenarios be hidden from the building agents? Who writes them, and where are they
    kept?
37. May an agent change or delete existing tests? Suggested: only if the proposal says so, and then
    you review it.
38. Where do the user tests run, so they don't take the focus or touch your settings?
39. What should each run keep: logs, screenshots, video? For how long, and where?
40. How do we check the reviewing agent: bugs planted on purpose, old bugs, or your own review of
    some of its work?

### Merging

41. Does it merge straight to `main`, or to an integration branch that you merge in the morning?
42. Which changes may be merged without you, and which never (dependencies, CI, migrations,
    security, deleting data, large changes, the cube itself)?
43. Who decides how risky a change is: fixed rules on paths and size, the proposal, or an agent?
44. Are pull requests still local `PR-*` branches, or GitHub pull requests? Using GitHub's CI or
    merge queue means pushing: would you allow that, and for which branches?
45. Should it use merge commits, rebase and fast-forward (as `prish-merge` does), or squash? One
    commit per feature has to survive it, and so do the task and proposal marks.
46. May an agent resolve conflicts? All of them, only simple ones, or none? Does a resolved pull
    request need a new review?
47. How many tries does each step get before it comes back to you? Suggested: two.
48. If `main` breaks after a merge, should the cube stop, revert the merge, or try to fix it? May it
    revert without asking?
49. How does `main` move forward when it is checked out with uncommitted work, or while you or other
    agents are committing to it?
50. Who removes merged worktrees and branches, and when? What happens to failed ones?
51. Does it ever push or make a release? Suggested: no.

### Safety and control

52. How isolated must an agent be before it runs without permission prompts: a worktree, WSL2, a
    container, a VM or a separate PC? Where do Windows builds run?
53. Which websites, tools and credentials may agents use? May they install dependencies?
54. Who may change the cube's own prompts, rules and checks? May the cube ever build or merge
    changes to itself?
55. How do you stop it: a command, a file, a button in Ops, from your phone? Should it finish the
    current step or stop at once?
56. After a crash, how does it know what was finished, so nothing is built or merged twice? Are the
    files and git enough, or does it need a database?

### Reports and results

57. How do you want to hear about the night: a file, Ops, a notification, or read aloud? What is
    worth interrupting you for?
58. What should the morning report start with: what was merged, what needs you, what failed, or
    what it cost?
59. What shows that it works: time saved, cost per merged change, reverts, bugs found later, or the
    time you spend reviewing?
60. How many good results does each step need before the next one, and what would move it back a
    step?
61. What would make you stop the project, or keep only pull requests without automatic merging?

## Sources

Our own: [example-big-merge-2026-12-08.md](example-big-merge-2026-12-08.md), the plan and the
status board of a merge of about 20 branches done with agents (Ops, 2026-12-08).

Read (Symphony and Gas Town only in part, as noted above):

- OpenAI Symphony: <https://openai.com/index/open-source-codex-orchestration-symphony/>,
  <https://raw.githubusercontent.com/openai/symphony/main/SPEC.md>
- Stripe Minions: <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents>,
  <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2>
- Anthropic: <https://www.anthropic.com/engineering/harness-design-long-running-apps>,
  <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
- Gas Town: <https://github.com/gastownhall/gastown>,
  <https://github.com/gastownhall/gastown/blob/main/docs/design/architecture.md>,
  <https://github.com/gastownhall/gastown/blob/main/docs/design/scheduler.md>
- DeepSeek: <https://api-docs.deepseek.com/quick_start/pricing>,
  <https://api-docs.deepseek.com/guides/anthropic_api>
- Claude plans: <https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>,
  <https://code.claude.com/docs/en/legal-and-compliance>

Search only, to read before relying on them:

- Ralph loop: <https://claytonfarr.github.io/ralph-playbook>,
  <https://linearb.io/blog/ralph-loop-agentic-engineering-geoffrey-huntley>
- Cursor: <https://cursor.com/blog/scaling-agents>, <https://cursor.com/blog/self-driving-codebases>
- StrongDM: <https://simonwillison.net/2026/Feb/7/software-factory/>,
  <https://law.stanford.edu/2026/02/08/built-by-agents-tested-by-agents-trusted-by-whom/>
- Gaming the tests: <https://arxiv.org/html/2511.21654v1>, <https://arxiv.org/html/2605.21384v1>,
  <https://arxiv.org/html/2511.16858v2>,
  <https://www.vincentschmalbach.com/how-to-stop-a-coding-agent-from-weakening-or-faking-tests-to-make-them-pass/>
- Merge queues: <https://graphite.com/blog/bors-google-tap-merge-queue>,
  <https://mergify.com/blog/the-origin-story-of-merge-queues>,
  <https://graphite.com/blog/merge-queue-batching>
- Conflicts: <https://arxiv.org/abs/2604.03551>, <https://arxiv.org/html/2607.04697v2>,
  <https://arxiv.org/html/2610.04779>
- Existing tools: <https://www.augmentcode.com/tools/open-source-agent-orchestrators>,
  <https://github.com/andyrewlee/awesome-agent-orchestrators>
- Claude Code sandboxes: <https://code.claude.com/docs/en/sandboxing>,
  <https://code.claude.com/docs/en/sandbox-environments>
- Flutter testing: <https://docs.flutter.dev/cookbook/testing/integration/introduction.html>,
  <https://docs.flutter.dev/ai/mcp-server>, <https://github.com/leancodepl/patrol>
