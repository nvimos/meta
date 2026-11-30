# Dependencies per language

The input for `bootstrap.ps1` and `bootstrap.sh` (TASK-116) and for the CI jobs in `design.md`.
Read from the config on 2026-11-28 (branch v2026), by a background agent; nothing was installed or
run.

How to read it:

- Unmarked rows come from the code; the file is named under each table
- `(inferred)` marks a reading or an assumption: an install source not written in the config, a
  dependency a tool needs that the config doesn't name. Confirm or delete
- Mason package names and their sources (npm, pypi, github, golang, composer) come from the local
  Mason registry (`nvim-data/mason/registries/github/mason-org/mason-registry/registry.json`)
- Install sources: winget IDs in `install.md` are facts; the other winget IDs and all apt/dnf names
  are `(inferred)`
- Parsers follow the per-language mapping in `openspec/changes/lang-treesitter-parsers/proposal.md`
  (TASK-212), checked against today's fixed list in `lua/lazyp/my/load-treesitter.lua`

## Findings on the way

- nvim-treesitter's `main` branch (the config's `branch = 'main'`) requires Neovim 0.12.0 or later
  and tree-sitter-cli 0.26.1 or later "installed via your package manager, **not npm**"
  (nvim-treesitter README, local checkout of 2026-11-07). The config says Neovim 0.11+
  (`install.md`, CLAUDE.md) and on Windows looks for the CLI in npm's global folder
  (`load-treesitter.lua`). Either the floor is 0.12 or treesitter pins `master` on 0.11 (inferred)
- `tests/Makefile` sets `SHELL := pwsh.exe`: on Linux the binary is `pwsh`, so the tests don't run
  there as they are (inferred; matters for the Linux CI job)
- `lint.mason` lists `phpcs` on every OS, while `lang/php.lua` leaves phpcs and the other PHP tools
  out on Windows because they need PHP on PATH; on Windows Mason installs a phpcs that needs a
  Windows PHP (`C:\tools\php83` on the author's machine) (inferred)
- `query` is in TASK-212's base list but not in today's install list
- No Python debug adapter (`debugpy`) and no C debugger (`codelldb`) is configured; Go debugging
  comes from go.nvim's own installs (`lua/lazyp/langs/go.lua`), not Mason

## Base

Needed whatever languages are on.

| Tool                 | Needed by                                                  | Windows                                        | Linux (apt / dnf)                |
|----------------------|------------------------------------------------------------|------------------------------------------------|----------------------------------|
| Neovim 0.11+ (0.12+) | everything; 0.12 for nvim-treesitter `main`                | `Neovim.Neovim`                                | release tarball, AppImage (inferred) |
| git                  | lazy.nvim clones, Mason, gitsigns, Neogit, gitconfig lang  | `Git.Git`                                      | `git`                            |
| curl                 | blink.cmp prebuilt matcher, Mason, nvim-treesitter, lookups | ships with Windows 10+ (`curl.exe`) (inferred) | `curl`                           |
| tar, gzip, unzip     | Mason (Unix: tar, gzip, unzip; Windows: GNU tar + 7zip or similar), nvim-treesitter (tar) | tar ships with Windows; `7zip.7zip` (inferred) | `tar gzip unzip`              |
| ripgrep (`rg`)       | genja-finder live grep and find, telescope                  | `BurntSushi.ripgrep.MSVC`                      | `ripgrep`                        |
| fd                   | genja-finder live find                                     | `sharkdp.fd` (inferred)                        | `fd-find` (Debian `fdfind`) (inferred) |
| es.exe (Everything)  | live find, tried before fd; optional                        | `voidtools.Everything` + es CLI (inferred)     | -                                |
| GNU make             | `tests/Makefile`, `<F2>` make targets, config `Makefile`    | `ezwinports.make` (inferred)                   | `make`                           |
| a C compiler         | every treesitter parser build; the config checks `CC`, cc, gcc, clang, clang-cl, cl (zig doesn't work) | `LLVM.LLVM` (clang-cl) | `gcc` or `clang`           |
| tree-sitter CLI      | builds the parsers (nvim-treesitter `main`)                 | npm `tree-sitter-cli` today; GitHub release per upstream (inferred) | GitHub release or cargo (inferred) |
| Node.js + npm        | Mason's npm packages (most servers), markdownlint-cli2, stylelint, js-debug, markdown-preview build | `OpenJS.NodeJS.LTS` | `nodejs npm` (or NodeSource) (inferred) |
| Python 3 + venv      | Mason's pypi packages (pyrefly, autotools-ls, yamllint, gitlint) in venvs | `Python.Python.3.13`     | `python3 python3-venv` (inferred) |
| PowerShell 7 (`pwsh`) | tests, Mason on Windows, powershell lang, terminals         | `Microsoft.PowerShell`                         | Microsoft's repo (inferred)      |
| a Nerd Font          | icons in statusline, tabline, pickers                      | nerdfonts.com (inferred)                       | nerdfonts.com (inferred)         |
| ssh                  | sshconfig parse errors, lazy clones over ssh                | Windows OpenSSH (`lua/genja/env.lua`)          | `openssh-client`                 |

Sources: `install.md`, `lua/lazyp/my/load-treesitter.lua`, `lua/lazyp/langs-comps/blink-cmp.lua`,
`lua/genja/env.lua`, the Mason README (Requirements), the nvim-treesitter README (Requirements).

Base parsers, always installed (TASK-212 base list plus the config's own): `lua`, `vim`, `vimdoc`,
`markdown`, `markdown_inline`, `regex`, `query`, `yaml` (for `yaml.ansible`), `xml`.

Completion features name theirs (TASK-212): `gitcommit`, `git_rebase`, `diff` (gitcommit);
`gitignore`, `gitattributes` (gitignore).

### Optional, outside the languages

| Tool                       | For                                                  | Install                              |
|----------------------------|------------------------------------------------------|--------------------------------------|
| claude (Claude Code)       | claudefterm, ask backends, commit messages           | npm or the native installer (inferred) |
| claude-agent-acp           | codecompanion chat over ACP                          | `npm install -g @agentclientprotocol/claude-agent-acp` |
| gemini, aichat, copilot    | other ask and commit backends                        | each tool's own (inferred)           |
| ollama                     | minuet ghost text, ask and commit backends           | `Ollama.Ollama` (inferred)           |
| lazygit                    | `:LazygitFterm`                                      | `JesseDuffield.lazygit` (inferred)   |
| glow                       | markdown preview in a pwsh window                    | `charmbracelet.glow` (inferred)      |
| WSL                        | phpactor and ansible-lint on Windows, WSL tasks      | `wsl --install`                      |
| Docker, DDEV               | container tasks, Xdebug in DDEV (`debug-ddev.lua`)   | Docker Desktop, ddev (inferred)      |

Sources: `install.md`, `lua/lazyp/langs-comps/codecompanion.lua`, `lua/genja/ext/debug-ddev.lua`.

### Linters not tied to a language

nvim-lint, `lua/genja/ext/lint.lua` (`by_ft`, `any`, `mason`). Each runs only when its command is
found; some only where their config file is (`ROOT_MARKERS`).

| Filetype     | Linter               | Mason package (source)                  | Needs                         |
|--------------|----------------------|-----------------------------------------|-------------------------------|
| markdown     | markdownlint-cli2    | `markdownlint-cli2` (npm)               | Node                          |
| markdown     | typos                | `typos` (github)                        | -                             |
| markdown     | vale                 | `vale` (github)                         | styles: `:ValeSync`           |
| gitcommit    | typos, gitlint       | `typos`; gitlint via genja-commit (pypi) | Python for gitlint           |
| yaml         | yamllint             | `yamllint` (pypi)                       | Python                        |
| yaml         | actionlint           | `actionlint` (github)                   | -                             |
| ansible      | ansible-lint         | none: runs inside WSL (`wsl.exe`)       | WSL distro with ansible-lint  |
| dockerfile   | hadolint             | `hadolint` (github)                     | -                             |
| any          | editorconfig-checker | `editorconfig-checker` (github)         | `.editorconfig` in the project |
| any          | gitleaks             | `gitleaks` (github)                     | -                             |

The language linters (selene, phpcs, golangci-lint, eslint, stylelint, ruff) are in their
language's table. checkmake and vint are off.

## Per language

A language is on in `enabled` (`genja-completion011/lua/genja/lsp/config.lua`, merged with the
machine's `lua/genja/lsp/local.lua`). On by default: bash, lua, vim, gitconfig, sshconfig, json.
Servers are lspconfig names; Mason installs them through mason-lspconfig, the tools by package
name (`lua/genja/lang/<name>.lua`, `servers` and `tools`).

Count: executables / Mason packages / parsers, the extras left out.

| Language   | Executables | Mason | Parsers | Default |
|------------|-------------|-------|---------|---------|
| bash       | 1           | 3     | 1       | on      |
| powershell | 1           | 1     | 1       | off     |
| lua        | 0           | 2     | base    | on      |
| vim        | 1           | 1     | base    | on      |
| make       | 1           | 1     | 1       | off     |
| gitconfig  | 1           | 0     | 1       | on      |
| sshconfig  | 1           | 0     | 1       | on      |
| json       | 1           | 1     | 1       | on      |
| css        | 1           | 2     | 2       | off     |
| html       | 1           | 1     | 1       | off     |
| php        | 2-3         | 3-7   | 6       | off     |
| go         | 1           | 2     | 6       | off     |
| typescript | 1           | 3     | 4       | off     |
| vue        | 1           | 2     | 1       | off     |
| angular    | 1           | 1     | 1       | off     |
| svelte     | 1           | 1     | 1       | off     |
| astro      | 1           | 1     | 1       | off     |
| c_cpp      | 0           | 1     | 2       | off     |
| python     | 1           | 2     | 1       | off     |

Everything on: 21 servers, 8 language tools and 13 linter packages, after duplicates (`ruff`,
`phpcs`) 40 Mason packages off Windows; 9 base, 5 feature and 32 language parsers, after
duplicates (`html`) 45 parsers. Counted from the tables below.

### bash

| Kind       | Name                                        | Notes                                     |
|------------|---------------------------------------------|-------------------------------------------|
| executable | node                                        | bashls is an npm package                  |
| Mason      | `bash-language-server` (npm) for `bashls`   |                                           |
| Mason      | `shellcheck` (github), `shfmt` (github)     | Windows: bashls gets mason's shellcheck.exe by full path |
| parser     | `bash`                                      |                                           |

### powershell

| Kind       | Name                                                    | Notes                           |
|------------|---------------------------------------------------------|---------------------------------|
| executable | pwsh                                                    | `powershell` (5.1) commented out |
| Mason      | `powershell-editor-services` (github) for `powershell_es` |                               |
| parser     | `powershell`                                            |                                 |

### lua

| Kind       | Name                                              | Notes                                   |
|------------|---------------------------------------------------|-----------------------------------------|
| Mason      | `lua-language-server` (github) for `lua_ls`       | logs to stdpath('log')                  |
| Mason      | `selene` (github)                                 | linter, only where `selene.toml` is     |
| parser     | `lua` (base)                                      |                                         |
| extra      | lazydev.nvim                                      | a plugin, comes with lazy.nvim          |

### vim

| Kind       | Name                                          | Notes                  |
|------------|-----------------------------------------------|------------------------|
| executable | node                                          | npm package            |
| Mason      | `vim-language-server` (npm) for `vimls`       |                        |
| parser     | `vim`, `vimdoc` (base)                        |                        |

### make

| Kind       | Name                                                      | Notes                        |
|------------|-----------------------------------------------------------|------------------------------|
| executable | python                                                    | pip package                  |
| Mason      | `autotools-language-server` (pypi) for `autotools_ls`     |                              |
| parser     | `make`                                                    |                              |
| extra      | checkmake                                                 | off by choice (2026-11-05)   |

### gitconfig

| Kind       | Name         | Notes                                              |
|------------|--------------|----------------------------------------------------|
| executable | git          | `ftplugin/gitconfig.lua` reports git's parse errors |
| parser     | `git_config` |                                                    |

### sshconfig

| Kind       | Name         | Notes                                               |
|------------|--------------|-----------------------------------------------------|
| executable | ssh          | `ftplugin/sshconfig.lua` reports ssh's parse errors |
| parser     | `ssh_config` |                                                     |

### json

| Kind       | Name                                | Notes       |
|------------|-------------------------------------|-------------|
| executable | node                                | npm package |
| Mason      | `json-lsp` (npm) for `jsonls`       |             |
| parser     | `json`                              |             |

### css

| Kind       | Name                           | Notes                                             |
|------------|--------------------------------|---------------------------------------------------|
| executable | node                           | npm packages                                      |
| Mason      | `css-lsp` (npm) for `cssls`    | vscode-langservers-extracted                      |
| Mason      | `stylelint` (npm)              | linter; the project's node_modules copy wins      |
| parser     | `css`, `scss`                  |                                                   |

### html

| Kind       | Name                          | Notes       |
|------------|-------------------------------|-------------|
| executable | node                          | npm package |
| Mason      | `html-lsp` (npm) for `html`   |             |
| parser     | `html`                        |             |

### php

| Kind       | Name                                                     | Notes                                       |
|------------|----------------------------------------------------------|---------------------------------------------|
| executable | WSL with a distro (Windows)                              | phpactor runs as `wsl.exe -e phpactor`      |
| executable | PHP 8.2+                                                 | in the distro on Windows (`:PhpactorWslInstall`, apt or dnf as root); on PATH elsewhere |
| executable | node                                                     | php-debug-adapter is a VS Code extension (inferred) |
| executable | composer                                                 | Mason's `pint` is a composer package (inferred) |
| Mason      | `phpactor` (github) for `phpactor`                       | not used on Windows: it runs in WSL         |
| Mason      | `laravel-ls` (github) for `laravel_ls`                   | Laravel projects                            |
| Mason      | `php-debug-adapter` (github)                             | all systems                                 |
| Mason      | `phpstan`, `php-cs-fixer`, `phpcs` (github), `pint` (composer) | not on Windows (`lang/php.lua`)        |
| Mason      | `phpcs` (github)                                         | also from `lint.mason`, every OS            |
| parser     | `php`, `php_only`, `phpdoc`, `blade`, `twig`, `html`     |                                             |
| extra      | drupal-check                                             | the project's `vendor/bin`, linter          |
| extra      | neotest-phpunit, neotest-pest, laravel.nvim, blade-nav    | plugins (`lua/lazyp/langs/`)                |
| extra      | DDEV with Xdebug in WSL                                  | `lua/genja/ext/debug-ddev.lua`              |
| extra      | WordPress stubs                                          | downloaded once into stdpath('data')        |

Count: Windows 3 executables (WSL, PHP in it, node) and 3 Mason packages (laravel-ls,
php-debug-adapter, phpcs), 4 if mason-lspconfig installs the unused phpactor too (inferred);
elsewhere PHP, node and composer, and 7 Mason packages.

### go

| Kind       | Name                                       | Notes                                        |
|------------|--------------------------------------------|----------------------------------------------|
| executable | go                                         | Mason builds gopls with `go install`         |
| Mason      | `gopls` (golang) for `gopls`               |                                              |
| Mason      | `golangci-lint` (github)                   | linter, only with a `.golangci.*`            |
| parser     | `go`, `gomod`, `gosum`, `gotmpl`, `templ`, `proto` |                                      |
| extra      | go.nvim binaries                           | its build runs `require('go.install').update_all_sync()`: `go install` of gofumpt, delve and the rest (inferred list) |
| extra      | nvim-dap, nvim-dap-ui                      | Delve debugging (`lua/lazyp/debug/dap.lua`)  |

### typescript

| Kind       | Name                                          | Notes                                           |
|------------|-----------------------------------------------|-------------------------------------------------|
| executable | node                                          |                                                 |
| Mason      | `tsc` (npm `typescript`) for `tsc`            | TypeScript 7 native server                      |
| Mason      | `eslint-lsp` (npm) for `eslint`               | starts only with an eslint config               |
| Mason      | `js-debug-adapter` (github)                   | Node and Chrome (`lua/genja/ext/debug-js.lua`)  |
| parser     | `typescript`, `javascript`, `tsx`, `jsdoc`    | `regex` is in the base list                     |
| extra      | eslint linter                                 | no Mason package: the project's node_modules/.bin |
| extra      | neotest-vitest, neotest-jest                  | plugins (`php-neotest.lua`)                     |
| extra      | Chrome                                        | for the Chrome debug config (inferred)          |
| extra      | Bun                                           | named in CLAUDE.md, nothing in the code found (inferred) |

### vue

Needs typescript on.

| Kind       | Name                                              | Notes                                   |
|------------|---------------------------------------------------|-----------------------------------------|
| executable | node                                              |                                         |
| Mason      | `vue-language-server` (npm) for `vue_ls`          | template and style blocks               |
| Mason      | `vtsls` (npm) for `vtsls`                         | `<script>` with @vue/typescript-plugin  |
| parser     | `vue`                                             | blade-nav.nvim wants it too             |

### angular

| Kind       | Name                                                 | Notes                                        |
|------------|------------------------------------------------------|----------------------------------------------|
| executable | node                                                 | and the project's `npm install`              |
| Mason      | `angular-language-server` (npm) for `angularls`      | uses the project's @angular/language-service |
| parser     | `angular`                                            |                                              |

### svelte

| Kind       | Name                                               | Notes                       |
|------------|----------------------------------------------------|-----------------------------|
| executable | node                                               |                             |
| Mason      | `svelte-language-server` (npm) for `svelte`        | projects with package.json  |
| parser     | `svelte`                                           |                             |

### astro

| Kind       | Name                                              | Notes                                |
|------------|---------------------------------------------------|--------------------------------------|
| executable | node                                              | and the project's typescript package |
| Mason      | `astro-language-server` (npm) for `astro`         | projects with astro.config.*         |
| parser     | `astro`                                           |                                      |

### c_cpp

| Kind       | Name                              | Notes                                                   |
|------------|-----------------------------------|---------------------------------------------------------|
| Mason      | `clangd` (github) for `clangd`    | needs compile_commands.json or guesses `-I`             |
| parser     | `c`, `cpp`                        | missing from today's list (TASK-212)                    |
| extra      | cmake, bear                       | `:CCompileDb` makes a compilation database              |
| extra      | a C compiler                      | already in the base list                                |

### python

| Kind       | Name                                 | Notes                                    |
|------------|--------------------------------------|------------------------------------------|
| executable | python                               | Mason's pypi packages run in a venv      |
| Mason      | `pyrefly` (pypi) for `pyrefly`       | types, completion, navigation            |
| Mason      | `ruff` (github) for `ruff`           | lint and format; also in `lint.mason`    |
| parser     | `python`                             | missing from today's list (TASK-212)     |

Sources for the per-language tables: `plug-wip/genja-completion011.nvim/lua/genja/lang/*.lua`,
`lua/genja/lsp/config.lua`, `lua/genja/ext/lint.lua`, `lua/lazyp/langs/*.lua`,
`lua/lazyp/debug/dap.lua`, `lua/genja/ext/debug-js.lua`, `lua/genja/ext/debug-ddev.lua`, the Mason
registry.
