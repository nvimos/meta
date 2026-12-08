# Let agents use Ops through MCP

Tags: ops, mcp, agents
Status: Open proposal (2026-12-08), aimed at Q1 2027. Nothing is built.

## Why

Agents work in the same repositories I review in Ops, and today they cannot see what I see or put
anything in front of me. An MCP server in Ops would let them. Git itself is not the point: agents
run git already. The value is in what only the running app has.

## What it could give

- **What I am looking at:** repository, branches, file, selected lines. "Fix this hunk" then means
  something.
- **Showing me things:** a file and line, or a change, opened in the diff.
- **Review notes going back:** I mark lines and write a remark; the agent reads them as a list.
- **Approving in the app:** the agent proposes a commit or merge; I see the diff and answer.
- **Tasks read one way:** tasks and proposals as Ops parses them.

A first step could be the first two, with nothing that writes. That is a suggestion, not decided.

## What I have said

- Interruptions are not a concern: an agent can have another instance of the app (2026-12-08).
- It is small next to the integrations of `ops-github-and-linear` (2026-12-08).

## Two protections, which are different things

**Who may connect** (a token). If Ops listens on a local port, any program on the machine could try
it, so it would be off unless switched on and would ask for a secret that only the agent was given.

**What a connected agent may do** (the safety point). Ops asks before work is lost
(`ops-ask-before-losing-work`), but those questions belong to the screens. A tool that discards,
switches or merges by calling the code underneath would do it with no question to anyone. So a tool
that can lose work would have to put the question on screen for me, or not exist. A token does not
help here: the agent that has it is the one doing the action. Read-only and "show me" tools do not
have this problem.

## Open questions

- Which of the benefits would I use?
- Which instance does an agent talk to? A second instance keeps it out of my way, but "what I am
  looking at" only means something in the instance I am using.
- How does an agent connect to an app that is already running: a local port, or a small helper that
  the agent starts? Not checked yet.
- Are there write tools at all, and which?

## Related documents

- `openspec/changes/ops-github-and-linear`: later sources that agents might also read
- `openspec/changes/ops-ask-before-losing-work`: the rule write tools would have to keep
- `openspec/changes/ops-security-posture`: what Ops trusts
- `openspec/changes/agentic-planning`: how agents and planning files fit; notes that Backlog.md has
  an MCP server of its own over the same files
