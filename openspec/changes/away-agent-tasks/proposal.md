# Away Team: resumable agent tasks and `away contract`

Tags: away, go, cli, agents, make
Status: Proposed, 2026-12-13
Builds on: `away-team`
Code: `ws/nvimos-away-team`

## Why

A project often has tasks left over that an agent could work through while I am away. I want to
schedule that the same way I schedule any long make job: the agent starts in the project, resumes
the remaining work, exits when it stops, and `away` learns how much is left. Claude, Vibe and Grok
should all be able to take that seat.

`away` already runs make targets and reads a `remaining work = yes|no [count=N]` line. What is
missing is an agreed pair of target names, and a way to get a working template.

## Use

In a project, I run `away contract`, copy what it prints into the Makefile and the two text files,
write my tasks as checkboxes, and run `away add away-resume agent=grok`. Later, `away list` shows the
remaining count and `away logs <id>` shows what the agent reported.

## The contract

A resumable project defines two targets:

- `away-resume`: one work session. It does some of the remaining work, exits, and ends by calling
  `away-remaining` in a fresh sub-make.
- `away-remaining`: cheap, changes nothing, prints `remaining work = yes|no [count=N]`.

When the job target is `away-resume`, `add` rejects the job if `away-remaining` is missing, and
seeds the count from it. Other targets keep today's behaviour (seeding from `remaining`).

The agent is an ordinary make variable (`agent=claude|vibe|grok`), so `away` knows nothing about
agents.

## `away contract`

Prints the template to stdout. It writes no files. The output has three labelled parts, with
comments saying what is required and what is only an example.

Makefile:

```make
# required by away: away-resume, away-remaining
# away runs these from sh, also when the rest of the Makefile uses pwsh
away-resume away-remaining: SHELL := sh
away-resume away-remaining: .SHELLFLAGS := -c

# optional: which agent does the work (away add away-resume agent=grok)
agent ?= claude
prompt = $$(cat away-prompt.md)

cmd_claude = claude -p "$(prompt)" --permission-mode acceptEdits
cmd_vibe   = vibe -p "$(prompt)" --trust --agent accept-edits
cmd_grok   = grok -p "$(prompt)" --permission-mode acceptEdits

away-resume: ## one agent work session
	$(cmd_$(agent))
	@$(MAKE) -s away-remaining

away-remaining: ## unfinished tasks, as away reads them
	@test -f away-tasks.md || exit 1; \
	 n=$$(grep -c '^- \[ \]' away-tasks.md); \
	 if [ "$$n" -gt 0 ]; then echo "remaining work = yes [count=$$n]"; \
	 else echo "remaining work = no [count=0]"; fi
```

`away-prompt.md`:

```markdown
Resume the unfinished tasks in away-tasks.md.
First check for half-done changes: an earlier session may have been stopped mid-edit.
Do one task at a time. Test it, commit it, then tick it off.
If a task needs my decision, write the question under it and go on to the next.
Never push. End with a short report: done, not done, why.
```

`away-tasks.md`, the example task:

```markdown
- [ ] Add a --version flag
  Done when: `mytool --version` prints the version and a test covers it.
```

A missing task file is an error, not "no work left".

## Not in this version

- Tasks that are not make targets.
- Agent support inside `away` (choosing models, parsing reports).

## Open questions

- Should `away add` with no target mean `away-resume`?
- The same project with `agent=grok` and `agent=claude` gives two jobs. Should `away-resume` allow
  only one job per folder?
- A time or turn limit may end the agent with a nonzero exit, which marks the job `failed`. Should
  the template ignore the agent's exit code and leave it to the stall guard?

## To verify

- The template has not been run. In particular: `sh` is found under `away`'s environment, and
  target-specific `SHELL` works under a pwsh Makefile.
- What each agent refuses in headless mode without a person to approve (tests, `git commit`).
