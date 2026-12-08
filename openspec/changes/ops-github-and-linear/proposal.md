# GitHub pull requests and issues, and Linear tasks, in Ops

Tags: ops, github, linear, integration
Status: A thought for the future (2026-12-08), aimed at Q3 2027, probably not before. Not decided,
nothing is to be built for it now.

## The thought

In my words (2026-12-08, tidied from voice):

> I'm not sure that lean is what I'm going for anymore. I want to implement GitHub as a source of
> issues, and Linear as a source of issues: tickets to work on, milestones and so on. I want to
> integrate GitHub PRs fully. Maybe not in Q1 2027, probably in Q3 2027. An MCP seems like peanuts
> compared to that.

## The first step, kept lean

- **GitHub pull requests, integrated fully:** with comments and the rest of a review, not only the
  diff Ops already draws between two local branches.
- **GitHub issues as a source of tasks.**
- **Linear as a source of tasks.**

Milestones are part of what a source brings. Jira is not in the first step.

## What this changes about what was written before

- Ops says "no real GitHub PR" today (`poc-nvim-backend/flutter.md`), and sync with GitHub Issues,
  Jira or Linear is a non-goal of the first Tasks mode (`poc-nvim-backend/flutter-project-man.md`).
  This thought revisits both.
- In my own use "pull request" means a local `PR-<slug>` branch. With real GitHub PRs beside them,
  the two need names that cannot be mixed up on screen.

## Open questions

- What is "fully" for a pull request: read, comment, review, approve, merge, create?
- Do remote sources become writable from the start, or read-only first?
- How does Ops sign in to GitHub and Linear, and where are the tokens kept?
- What is shown offline, and how often is anything fetched?
- Does `ops-mcp-server` expose these sources to agents too?

## Related documents

In this repository:

- `openspec/changes/task-sources`: one task model with sources behind it; already checks the fields
  of GitHub issues and Linear on paper. Its open questions apply here.
- `openspec/changes/team-planning`: a team of 5 to 7, the case where the work lives in these services
- `openspec/changes/ops-initiatives`: grouping above tasks; says it is not Linear's
- `openspec/changes/ops-pr-task-jump`, `openspec/changes/ops-commit-task-marks`: from a local review
  to its task and back; a bare `#17` already means a GitHub issue
- `openspec/changes/auto-merge`: asks whether pull requests stay local branches or become GitHub's
- `openspec/changes/ops-security-posture`: what Ops trusts, which stored tokens would add to
- `poc-nvim-backend/flutter.md`, `poc-nvim-backend/flutter-project-man.md`: the original non-goals

In `nvimos/ops`:

- `doc-wip/readme.2026-11-23.december-roadmap.md`: parks GitHub issues, PRs and Linear until a real
  user asks
- `doc-wip/feedback/Assessment of the Ops GUI concept.md`: compares Ops with Linear and the GitHub
  tools
