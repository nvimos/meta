# ops: check a commit for passwords and keys before it is made

Tags: ops, git, security
Status: Open proposal, for after the 2026 release. No backlog task yet.
Milestone: Q1 2027
Milestone-Id: m-3

## Why

Ops makes commits: the Changes mode stages files and hunks and commits them with the message
field. Nothing stops a password, an API key or a token from going in with them, and once a commit is
pushed the secret is public, in the history, and has to be rotated. It happened close by on
2026-12-03: the snappy fixture made from the home folder (TASK-252) needed a rules file and a secret
check before it was safe to commit. The same check belongs in front of every commit Ops makes.

## The idea

When I commit in Ops, it reads what is about to go in (the staged changes: added lines of text
files, and the names of new files) and looks for credentials. Nothing found: the commit goes
through as today, with no extra step and no delay I can feel. Something found: the commit stops
and a modal lists each hit as file, line and kind ("line 12 of `.env`: an AWS access key"), the
secret itself masked except for its first characters. From there I can:

- **Cancel**, and the diff opens on the first hit so I can unstage or edit it
- **Commit anyway**, once, for a hit I know is fine (a test fixture's fake key)
- **Mark as not a secret**: the line goes into an allow list in the repository (a fingerprint of
  file, rule and value, not the value itself), so it never stops a commit again

The check runs on what is staged, not on the whole file, so an old secret that is already in the
history doesn't stop every later commit. It also looks at the commit message.

## What it looks for

- private keys: PEM blocks (`BEGIN ... PRIVATE KEY`, RSA, EC, OpenSSH, PGP), PuTTY keys
- passwords: an assignment to a password, passphrase or secret in config, code, `.env` files and
  YAML; a `password <value>` line (`.netrc`, `sshd`-style); a password inside a URL
  (`https://user:pass@host`); connection strings with a password (databases, Azure storage)
- API keys of known shapes: GitHub (`ghp_`, `github_pat_`, `gho_`, `ghs_`), GitLab (`glpat-`),
  OpenAI and Anthropic (`sk-`, `sk-ant-`), AWS access keys (`AKIA`, `ASIA`) and secret keys, Google
  (`AIza`), Slack (`xox?-`, webhooks), Stripe (`sk_live_`, `rk_live_`), npm (`npm_`), PyPI (`pypi-`),
  Twilio, SendGrid, Azure keys; plus a generic `api_key = <long value>`
- tokens: JWTs (`eyJ....eyJ....`), bearer tokens in headers, session cookies
- single sign-on and OAuth: OAuth client secrets (Google `GOCSPX-`, generic `client_secret`),
  refresh and access tokens, OIDC id tokens (JWTs), SAML assertions and signing keys
- other credentials: ssh public keys and `known_hosts` lines (not secret, but they map the user's
  machines; a warning, not a stop), `.npmrc` / `.pypirc` / `.docker/config.json` auth entries,
  Kubernetes kubeconfig tokens and client keys, files whose name says what they hold (`id_rsa`,
  `*.pem`, `*.p12`, `*.pfx`, `*.keystore`, `credentials.json`, `.env`)
- emails: a warning rather than a stop (commit authors and docs are full of them)

A high-entropy check (a long random-looking string assigned to something) catches keys of shapes
nobody listed, as a warning, since it has the most false alarms.

## Where it starts: the fixture tool's pattern

The snappy fixture tool (`tool/files_fixture.dart` in nvimos-ops, TASK-252) already keeps the text
of any file with a secret-like string out of a public fixture. Its pattern, as of 2026-12-03, is the
seed of the check (Dart, case-insensitive, multi-line):

```dart
final _secret = RegExp(
  r'BEGIN [A-Z ]*PRIVATE KEY|ssh-(rsa|ed25519|dss|ecdsa)[^ ]* AAAA|ghp_[A-Za-z0-9]{20,}|github_pat_|'
  r'\bsk-[A-Za-z0-9_-]{20,}|xox[bpas]-|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{30,}|eyJ[A-Za-z0-9_-]{20,}\.eyJ|'
  r'''\b(api[_-]?key|apikey|secret|token|passw(or)?d|passphrase)\b["' ]*[:=]["' ]*[^\s"']{4,}|'''
  r'^[ \t]*(?:password|passwd|passphrase)[ \t]+\S+[ \t]*$|'
  r'[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)*\.[a-z]{2,}',
  caseSensitive: false,
  multiLine: true,
);
```

The check splits it into named rules (one kind per rule, so a hit can say what it found and the
allow list can name the rule), adds the kinds above, and moves into the app; the fixture tool then
uses the same rules instead of its own copy.

## Use cases

- I stage `deploy/.env` with `DATABASE_URL=postgres://app:hunter2@db/prod` and press Commit. The
  modal says "line 3 of `deploy/.env`: a password in a URL", masked. I cancel, unstage the file and
  add it to `.gitignore`.
- A test in my repository holds `AKIAIOSFODNN7EXAMPLE`, AWS's documented fake key. The commit stops
  once; I mark it as not a secret, and the allow list remembers it.
- I commit a README with my email in it: a warning line in the modal, Commit goes ahead with one
  click.

## Technical

- a `SecretScan` under `lib/` (pure Dart, testable without widgets): rules with an id, a kind, a
  severity (stop or warn) and a pattern; input the staged diff's added lines with file and line
  numbers, and the new file names; output hits with a masked excerpt
- the commit action (`ChangesState` commit, the commit modal) runs it before calling the backend:
  staged diff from the backend (`git diff --cached` through `RepoBackend`, both backends), so the
  Neovim and local modes behave the same
- fast path: a commit of a few files scans in milliseconds; a big commit scans in the background
  with the modal's Commit button waiting, never the UI thread
- the allow list: a file in the repository (`.nvimos/secrets-allow`, one fingerprint per line:
  rule id, path, a hash of the value), so a team shares it
- whether to also read `gitleaks` config (`.gitleaks.toml`) when a repository has one, or run
  `gitleaks` itself when it is installed, is an open question; the built-in rules work without it
- tests: one fixture line per rule that must hit, and look-alikes that must not (`password:` with no
  value, `token` in prose, `sk-` in a CSS class)

## Open questions

- stop or warn for each kind (the list above is a first guess)
- whether the check also runs on pushes, merges and rebases Ops makes, or only on commits
- whether Ops should offer to rewrite the last, unpushed commit when a secret is found after the fact
