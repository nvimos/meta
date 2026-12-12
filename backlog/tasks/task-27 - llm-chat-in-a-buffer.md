---
id: TASK-27
title: 'llm chat in a buffer'
status: Needs Test
assignee: []
created_date: '2026-11-05'
labels:
  - project:nvim-config
  - todo-ideas
  - ideas-october
  - todo-2026-neovim011
  - release-v2026
dependencies: []
ordinal: 27000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

LLM chat in a buffer, like the browser chat

Change: `openspec/changes/llm-chat-buffer/`

- open a buffer, ask; it thinks, appends the answer; type a follow-up below it, the next answer is appended; one running conversation
- maybe a separate input buffer (simpler), but questions and answers live in the chat buffer
- folds: questions close automatically as folds; responses can be closed by hand when needed
- likely an extension of the genja-ask popup (plug-wip/genja-ask.nvim)
- survey session, test steps and questions: `backlog/docs/doc-7 - llm-chat-survey.md`
- first: survey existing chat plugins (codecompanion, avante, gp.nvim, parrot, others); use one only if its interface fits
  the mental model above; otherwise build our own and take the ideas that work (what to do, what to avoid)
- any provider, not tied to ChatGPT
- today: codecompanion.nvim chat with Claude Code over ACP (lua/lazyp/langs-comps/codecompanion.lua,
  doc-wip/readme.idea19-companion.md) already works this way; genja-ask popup is one question, one answer;
  minuet covers ghost text. Find out what's missing in codecompanion before building one

From `todo-ideas.md`, section "ideas october".
- v2026 release checklist item 9 (was TASK-49): LLM chat: survey first (`backlog/docs/doc-7 - llm-chat-survey.md`), then use one or build on...

## Ranking

- ask: spec (survey first)
- tokens: ~15k for the survey

## Decisions 2026-11-27

- this round stops at the survey: `backlog/docs/doc-7 - llm-chat-survey.md` gets the plugins that chat in a buffer and how each interface fits the mental model above
- no code and no pick between theirs and genja-ask yet; that is the next round's question
- written in a background agent: PR branch `PR-llm-chat-survey` in meta

## Progress

- 2026-11-28: survey written into `backlog/docs/doc-7 - llm-chat-survey.md`, section "Survey
  2026-11-28" (commit 00d8ad4): 13 plugins, best fits, what codecompanion lacks, ideas to take and
  to avoid, arguments for theirs versus genja-ask; desk survey only, nothing installed or run

## Progress

- 2026-12-06: the cheap route taken: codecompanion (installed, Claude Code over ACP) with answered questions folded closed
  by a `foldexpr` on its `## Me` headers: `lua/genja/chat-folds.lua`, enabled from `lua/lazyp/langs-comps/codecompanion.lua`
  (nvim branch `PR-release26-cleanup`, commit d930624; change `llm-chat-buffer` task 1.3). The question being typed never
  folds; answers stay open; `zo` / `za` open a question. Checked headless on a sample buffer, not in a real chat.

**Decision (review):** 2026-12-06: picked "use codecompanion" over building on genja-ask (survey doc-7: no streaming, cancel
or provider code to own). That is the open choice of change task 1.2; revert it if you want genja-ask extended instead.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `:CodeCompanionChat`, ask twice: the first question is folded, the current one is not, answers are open
- [ ] a ten-turn conversation on two providers (change task 2.1)

## Original notes

```markdown
- [ ] LLM chat in a buffer, like the browser chat (2026-11-05; an idea, to be fleshed out)
  - open a buffer, ask; it thinks, appends the answer; type a follow-up below it, the next answer is appended; one running conversation
  - maybe a separate input buffer (simpler), but questions and answers live in the chat buffer
  - folds: questions close automatically as folds; responses can be closed by hand when needed
  - likely an extension of the genja-ask popup (plug-wip/genja-ask.nvim)
  - survey session, test steps and questions: todo-test/llm-chat-survey.md
  - first: survey existing chat plugins (codecompanion, avante, gp.nvim, parrot, others); use one only if its interface fits
    the mental model above; otherwise build our own and take the ideas that work (what to do, what to avoid)
  - any provider, not tied to ChatGPT
  - today: codecompanion.nvim chat with Claude Code over ACP (lua/lazyp/langs-comps/codecompanion.lua,
    doc-wip/readme.idea19-companion.md) already works this way; genja-ask popup is one question, one answer;
    minuet covers ghost text. Find out what's missing in codecompanion before building one
```
