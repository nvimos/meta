---
id: doc-7
title: 'llm-chat-survey'
type: other
created_date: '2026-11-11'
---

# LLM chat: survey before building our own

Status: not started (prepared 2026-11-05). Resume here before building the chat.
Idea: todo-ideas.md, "LLM chat in a buffer, like the browser chat".
Runs alongside the Kubernetes YAML work.

Goal of the survey: find a plugin whose chat fits the model below, or collect
the ideas worth taking (and the ones to avoid) for our own, built on genja-ask.

## The model (from the idea)

- Open a buffer, ask; the answer is appended; a follow-up goes below it; one conversation.
- Input may live in a separate buffer, but questions and answers stay in the chat buffer.
- Questions fold automatically; responses can be folded by hand.
- Any provider.

## Plugins to look at

Check each one's repo first: last commit, open issues, Windows support.

1. codecompanion.nvim: already installed (lua/lazyp/langs-comps/codecompanion.lua,
   doc-wip/readme.idea19-companion.md). Tested first.
2. avante.nvim: sidebar chat, Cursor-like.
3. gp.nvim: chat as markdown files, buffer-centric.
4. parrot.nvim: fork of gp.nvim, more providers.
5. CopilotChat.nvim: Copilot only.
6. sidekick.nvim (folke): CLI agents in a terminal, plus NES.
7. Others found during the check (e.g. model.nvim, ChatGPT.nvim).

## Test session: codecompanion (one step per question)

Before: claude-agent-acp installed (`npm install -g @agentclientprotocol/claude-agent-acp`),
CLAUDE_CODE_OAUTH_TOKEN in the environment.

1. `:CodeCompanionChat`: where does the chat open (split, float, tab)?
2. Ask a question: does the answer stream into the same buffer?
3. Ask a follow-up below the answer: appended in the same buffer, context kept?
4. Folds: can questions and answers be folded? Automatically?
5. Send the current buffer or a selection as context: which keys?
6. Switch provider mid-chat (e.g. ollama): possible, and how?
7. Close and reopen nvim: can the chat be restored or saved as a file?
8. Speed: time from submit to first text, compared with genja-ask.

## Questions for the user (ask in the survey session, not before)

1. Where should the chat open: split, float, its own tab?
2. Type the question in the chat buffer itself, or in a separate input buffer?
3. How should questions and answers be marked (headings like `## Me` / `## Assistant`, a separator line)?
4. Folds: which part folds by default, and with which keys are they toggled?
5. Stream the answer as it arrives, or show it when complete?
6. Keep chats as markdown files? Where: per project, or in stdpath('data')?
7. Context: how do files, a selection or the current buffer get into a question?
8. One provider per chat, or switch mid-chat?
9. Answers only, or may the chat edit code (agent mode)?
10. Keys: submit, cancel, new chat, yank a code block, jump between questions.
11. Should the genja-ask popup grow into the chat (popup answer -> "continue in chat")?
12. After testing codecompanion: what didn't fit?

## Survey 2026-11-28 (desk survey, nothing installed or run)

Written by a background agent from the repos' READMEs, docs and default configs, fetched through
the GitHub API on 2026-11-28. Stars and last push are from the API that day. Nothing was installed
or tried by hand; the codecompanion test session above is still open. Facts come from the READMEs
or config files; `(inferred)` marks a reading of them.

The model, short: one buffer, ask, answer appended, follow-up below it; questions fold by
themselves, answers by hand; any provider.

### At a glance

| Plugin        | Stars | Pushed  | Chat in             | Follow-up in       | Providers          |
|---------------|-------|---------|---------------------|--------------------|--------------------|
| codecompanion | 7.0k  | 2026-11 | split/float/buffer  | same buffer, split | any HTTP + ACP     |
| avante        | 18.2k | 2026-11 | sidebar             | input window       | any HTTP + ACP     |
| gp.nvim       | 1.3k  | 2025-08 | markdown file       | same buffer        | OpenAI-compatible  |
| parrot.nvim   | 0.8k  | 2026-11 | markdown file       | same buffer        | OpenAI-compatible  |
| CopilotChat   | 3.6k  | 2026-10 | split or float      | same buffer        | Copilot (+ custom) |
| model.nvim    | 0.4k  | 2025-07 | `mchat` file        | same buffer        | any, Lua prompts   |
| agentic.nvim  | 0.7k  | 2026-11 | sidebar             | input panel        | ACP only           |
| magenta.nvim  | 0.5k  | 2026-11 | sidebar             | input buffer       | Anthropic, OpenAI  |
| sllm.nvim     | 0.1k  | 2026-02 | float or split      | prompt             | `llm` CLI          |
| ChatGPT.nvim  | 4.0k  | 2026-01 | popup layout        | input popup        | OpenAI (+ host)    |
| ogpt.nvim     | 0.2k  | 2025-01 | popup or edgy       | input popup        | ollama, others     |
| gen.nvim      | 1.5k  | 2025-05 | float or split      | prompt             | ollama             |
| sidekick.nvim | 2.8k  | 2026-09 | terminal with a CLI | the CLI            | the CLI's          |

### codecompanion.nvim (olimorris)

- Where: a markdown buffer, filetype `codecompanion`; `display.chat.window.layout` is
  `float|vertical|horizontal|tab|buffer` (default `vertical`); `buffer` puts it in the current
  window like a plain file
- Follow-up: typed at the bottom of the same buffer under an H2 header; `<CR>` / `<C-s>` send;
  `display.chat.input.layout = 'split'` moves typing to an input split below (not for `float`);
  `gm` queues a follow-up while the answer streams
- Folds: reasoning folded by default (`fold_reasoning`), context optionally (`fold_context`), `gf`
  folds all code blocks; user messages are not folded, by option or by default
- Providers: Anthropic, OpenAI, Gemini, Copilot, Ollama, Mistral, DeepSeek, OpenRouter and more over
  HTTP; `ga` switches adapter and model inside a chat
- ACP: built in; Claude Code (through claude-agent-acp), Codex, Gemini CLI, Copilot CLI, OpenCode
  and others; this is what the config uses today
- Saving: no built-in save or restore of a chat; the community extension
  `ravitemer/codecompanion-history.nvim` does it (0.2k stars, last push 2026-01-22)
- Maintenance: very active, releases, CI, 23 open issues
- Windows: not documented; closed issues on curl under Windows (2026-08) and a frontmatter parser on
  Windows (2025-12), so it is used there
- Fit: closest of the maintained plugins. Same buffer, appended answers, follow-up below, any
  provider and ACP all match. Misses: questions don't fold by themselves, the buffer is a special
  filetype and not a file you keep, and it is a large plugin (actions, tools, workflows, MCP) for a
  chat

### avante.nvim (avante-corp, was yetone)

- Where: a sidebar (right by default) with a separate input window under it; Cursor-style
- Follow-up: in the input window; answers in the sidebar
- Folds: none described
- Providers: Claude, OpenAI, Gemini, Copilot, ollama and others; `acp_providers` with claude-code,
  codex, gemini
- Maintenance: most stars (18k), very active
- Windows: a build step (`Build.ps1` on Windows, prebuilt native libraries); open issue 2026-11-21:
  update fails on Windows because a DLL is locked; `use_absolute_path` is "required for Windows" in
  the img-clip example
- Fit: poor. Sidebar chrome, an IDE look, apply-diff workflow; the opposite of "plain on the
  surface". Native build on Windows adds a moving part

### gp.nvim (Robitx)

- Where: a plain markdown file in `stdpath('data')/gp/chats`, autosaved; opens in the current
  window, `split`, `vsplit`, `tabnew` or `popup`
- Follow-up: typed in the same buffer after the `💬:` prefix; `<C-g><C-g>` asks; the answer streams
  in under `🤖:[agent]`
- Folds: none built in; it is markdown, so the user's own fold rules would work (inferred)
- Providers: OpenAI, Anthropic, Gemini, Copilot, Perplexity, ollama, any OpenAI-compatible end point
- ACP: no
- Saving: every chat is a file; `:GpChatFinder` searches them
- Maintenance: last push 2025-08, 72 open issues; slowing down
- Windows: README says "Linux, BSD and Mac OS should be covered"; closed Windows issues on
  `:GpChatToggle` and `:GpChatFinder` (2024)
- Fit: the interface matches the model best: a file you type in, answers appended, follow-ups below.
  Missing: question folds, ACP; maintenance is the risk

### parrot.nvim (frankroeder)

- Where: like gp.nvim (it is a fork): chats are `.md` files in `stdpath('data')/parrot/chats`;
  targets current window, `split`, `vsplit`, `tabnew`, popup
- Follow-up: same buffer after `🗨:`; `<C-g><C-g>` responds
- Folds: none described
- Providers: OpenAI, Anthropic, Gemini, xAI, ollama, any OpenAI-compatible (Perplexity, Mistral,
  Groq, DeepSeek, GitHub Models); separate chat and command models
- ACP: only Grok Build CLI (`grok agent stdio`); no Claude Code
- Maintenance: active (2026-11-23), 8 open issues; needs nvim 0.11+, dropped plenary, uses
  `vim.system`; fzf-lua optional
- Windows: no Windows issues found, none documented
- Fit: same good interface as gp.nvim and maintained. States "no autonomous agent loops" and "no
  hidden requests"; close to the Vim feel. Missing: question folds, Claude Code over ACP

### CopilotChat.nvim (CopilotC-Nvim)

- Where: `window.layout` `vertical|horizontal|float|replace` (`replace` reuses the current window)
- Follow-up: the prompt is typed at the bottom of the same buffer; `<C-s>` / `<CR>` submit
- Folds: `auto_fold = true` "automatically folds non-assistant messages": the questions fold, the
  answers stay open. The only plugin found that does the model's fold rule out of the box
- Providers: `copilot` and `github_models` built in; a provider interface for custom ones
- ACP: no
- Saving: `:CopilotChatSave` / `:CopilotChatLoad`
- Maintenance: active (2026-10-23)
- Windows: tiktoken build issues on Windows (2025, closed); the Makefile once failed on Windows 11
- Fit: the buffer and fold behaviour match; tied to Copilot in practice. The fold idea is the thing
  to take

### model.nvim (gsuuon)

- Where: an `mchat` filetype buffer; `:Mchat`, `:horizontal Mchat`, `:tab Mchat`
- Follow-up: in the same buffer, then `:Mchat` again; messages and settings can be edited anywhere
  before sending
- Folds: the `mchat` tree-sitter grammar gives highlights and folds (header, options, system
  message)
- Providers: any; prompts are Lua functions, many providers included
- Saving: save as `name.mchat`, reopen and continue
- Maintenance: last push 2025-07; quiet
- Fit: good idea (the chat is an editable file with its own grammar and folds), but a custom grammar
  and Lua prompt building are more machinery than wanted

### agentic.nvim (carlos-algms)

- Where: a sidebar (right, left or bottom) with an input panel
- Follow-up: in the input panel
- Folds: finished tool calls fold automatically; `za`, `zo`, `zc`, `zR`, `zM` work
- Providers: ACP only: claude-agent-acp, gemini, codex, opencode, cursor, copilot and others; switch
  provider mid-chat keeping history; no plain HTTP models
- Sessions: shared with the terminal agent; resume a CLI session in nvim and back
- Maintenance: active (2026-11-08)
- Windows: a closed ENOENT setup bug on Windows (2026-07); image paste uses `powershell.exe`
- Fit: interesting for Claude Code (sessions shared with the CLI), but a sidebar and ACP only; no
  ollama or plain API

### magenta.nvim (dlants)

- Where: a sidebar with chat and input buffers, one pair per thread
- Providers: Anthropic first; others dropped, OpenAI later restored
- Fit: poor; agent-first, provider-bound, a TypeScript sidecar

### sllm.nvim (mozanunal)

- Where: float or split (`window_type`); a wrapper over Simon Willison's `llm` CLI
- Providers: whatever `llm` plugins are installed (Anthropic, OpenRouter, ollama ...); history from
  `llm`'s own log
- Windows: open issue (2025-08): whole files can't be added as context on Windows
- Fit: small and thin, like genja-ask's CLI backends; not a running buffer you type into

### Others, briefly

- ChatGPT.nvim (jackMort): popup layout with an input box; OpenAI with a custom host; code blocks
  fold with `za`. Popup UI, 111 open issues. Poor fit
- ogpt.nvim (huynle): popups or edgy; ollama and others. Quiet since 2025-01. Poor fit
- gen.nvim (David-Kunz): ollama prompts in a float or split. Quiet since 2025-05. Not a chat buffer
- sidekick.nvim (folke): a terminal running the AI CLI (claude, gemini, codex ...) plus Copilot
  NES. Same idea as `:ClaudeFterm`; not a chat buffer

### Best fits

1. codecompanion: same buffer, `layout = 'buffer'`, any provider and ACP; already installed
2. parrot.nvim (and gp.nvim, its parent): the chat is a plain markdown file, typed in directly;
   maintained; no ACP for Claude Code
3. CopilotChat: has the fold rule (questions fold, answers open) but is Copilot-bound

None does all four parts of the model. Nobody folds questions by default except CopilotChat.

### What codecompanion lacks against the model

- Questions don't fold automatically; only reasoning, context and code blocks do
- The chat is a scratch buffer of filetype `codecompanion`, not a markdown file; keeping or
  reopening a chat needs the history extension
- Plain markdown tools (folds by heading, `gq`, search) work only as far as the special buffer
  allows (inferred)
- Size: actions, inline edits, tools, workflows, MCP, rules; a chat uses a small part
- Starting an ACP agent takes seconds per chat (from readme.idea19-companion.md)
- Windows is not documented (from readme.idea19-companion.md; Windows bugs do get fixed upstream)

What it has that the model needs: same-buffer follow-ups, streaming, `ga` to switch provider in a
chat, Claude Code over ACP, `{` `}` between chats, an optional input split.

### Ideas worth taking

- The chat is a markdown file you type in (gp, parrot, model.nvim): no special window, save and
  reopen work like any file, `:e` restores a chat
- A plain prefix or H2 header per turn (`## Me`, `💬:`); the header is also the fold boundary
- Fold the non-assistant messages, answers open (CopilotChat `auto_fold`)
- Fold reasoning and tool output by default (codecompanion, agentic)
- One send key that works in normal and insert mode (`<C-s>`, `<C-g><C-g>`)
- Queue a follow-up while the answer streams (codecompanion `gm`)
- Switch provider and model inside one chat (codecompanion `ga`, agentic)
- Paste a selection into the latest chat (`:GpChatPaste`, `:PrtChatPaste`)
- Repo instructions file read into the system prompt (`.gp.md`, `.parrot.md`); here CLAUDE.md
- Search old chats with the finder (`:GpChatFinder`); here genja-finder over the chat folder
- Separate chat and command models (parrot): a fast model for one-off asks, a capable one for chats

### Things to avoid

- Sidebars and input windows always open (avante, agentic, magenta): screen space and IDE look
- Native builds and sidecars (avante's Rust libraries, magenta's TypeScript): a moving part on
  Windows
- Being tied to one vendor (CopilotChat, magenta, ChatGPT.nvim)
- Emoji prefixes as the only turn marker: hard to type and to search (inferred)
- Special filetypes that need their own grammar (model.nvim's `mchat`)
- Background requests and agent loops that run without asking (parrot's README names this as a
  reason it exists)

### Arguments, theirs versus building on genja-ask

Not decided here; the next round's question.

For using one (codecompanion, parrot):

- codecompanion is installed, works with Claude Code over ACP, and covers most of the model with
  `layout = 'buffer'`; question folds could be a `FileType codecompanion` autocmd on our side
  (inferred)
- parrot is maintained, small, and its chat files are plain markdown; adding a fold rule on
  `markdown` in its chat folder is local config (inferred)
- No streaming, provider or cancel code to write and keep

For building on genja-ask:

- genja-ask already has six backends, sessions for `claude -p`, model and effort cycling, a log
- The model is small: one markdown file, append, fold questions; backends and
  sessions exist in genja-ask and genja-util; streaming into a buffer does not (inferred)
- Our own interface keeps the Vim feel and the keys of the ask popup; "continue in chat" from the
  popup is natural
- No Claude Code over ACP today; `claude -p` with a session gives a running conversation without it
- Costs: streaming into a buffer, cancel, and every provider quirk become ours

### Not verified

- Nothing was installed or run; fold, layout and key behaviour is as the READMEs and default configs
  describe it
- Windows notes are from issue titles, not from trying
- codecompanion's chat with Claude Code over ACP on this machine is still untested (test session
  above)
