# Away Team: prefix matching for commands and flags

Tags: away, go, cli, args, parsing
Status: Proposed, 2026-12-13
Builds on: `away-team`
Code: `ws/nvimos-away-team`

## Why

`away` has several subcommands and a growing flag set. Typing should forgive:
`away l` should invoke `list`, `away add . build --tim 5m` should be accepted
for `--timeout` when that is the only matching flag. But forgiving must never
mean guessing wrong: an ambiguous prefix shows the candidates and runs
nothing.

## Rules

1. **Prefix matching, commands first.** The first argument matches a
   subcommand if exactly one subcommand name has it as a (case-insensitive)
   prefix. `l` → `list`, `ad` → `add`, `c` → ambiguous (cancel/contract…),
   `co` → still ambiguous if completion exists.
2. **Ambiguity never runs.** When a prefix matches more than one subcommand,
   away prints `away: ambiguous command "<prefix>", could be: <candidates in
   display order>` on stderr and exits 2. Nothing executes.
3. **No match falls through to `add`.** A first argument that matches no
   subcommand (and is not a prefix-unique match) is treated today: bare
   make target, the invocation is `add`. Prefix matching must not steal
   opaque make target names — a project with a target named `st` still
   schedules `away st` because `st` is not a unique subcommand prefix; it
   would be refused as `add st` per admission rules.
4. **Case handling.** Matching is case-insensitive: `L`, `l`, `List` all
   match `list`. Case is not a distinct signal: `-V` and `-v` denote the
   same thing unless both spellings exist as separate flags in the same
   command's spec. When only one casing of a flag is defined, any casing
   the user types resolves to it. When both are defined, case disambiguates
   exactly as typed (today's behaviour). The same rule applies to
   subcommands, which are currently all lowercase — `away LIST` works.
5. **Flags follow the same rules.** Short flags (`-v`) and long flags
   (`--json`) each match by unique case-insensitive prefix within the
   command's own spec: `--tim` → `--timeout` when unique; `-i` stays exact
   (single letters are their own prefix). Ambiguous long prefixes
   (`--o` if two `--o*` flags exist in one command) print the candidates on
   stderr, exit 2, run nothing. An ambiguous short/long prefix inside a
   bundle (`-jwf`) also refuses with candidates — bundles only bundle
   exact, unambiguous flags.
6. **Values and pass-through are untouched.** `--` still ends option
   parsing; `VAR=value` positionals are stored verbatim (D36); a prefix
   match never rewrites what the user typed — the resolved full name is
   used only for routing and lookup, error messages quote what the user
   typed plus the resolved name.
7. **Help and version stay exact-or-prefix.** `h`/`he` resolve to help;
   `v` is careful: with `-v` (verbose, list-only) and `-V` (version) both
   existing, rule 4 applies per command spec — global `away v` at the
   command position resolves to a subcommand if one matches, else the
   global `-V`/`--version` synonyms.

## Where it lives

`internal/args` gains the resolver (pure, table-testable); `internal/cli`
keeps only wiring. The resolver works on a spec (the same `args.Spec`
already declared per command), so flags resolve within their command and
never across commands.

## Errors

- Ambiguous command: `away: ambiguous command "c", could be: cancel,
  completion, contract` (display order), exit 2.
- Ambiguous flag: `away list: ambiguous flag "--j", could be: --json`,
  exit 2 — with one candidate it would have just matched, so candidates
  lists only ever appear with two or more matches.
- Unknown (no match at all): today's behaviour, unchanged.

## Not in this version

- Fuzzy matching (edit distance), abbreviations that skip letters, shell
  completion changes (completion's `__complete` can later reuse the same
  resolver to offer candidates).
- Prefix matching for job ids in `cancel`/`logs` — those already have
  their own id-prefix semantics in the store.

## Open questions

- Should an ambiguous prefix that is ALSO a valid make target name prefer
  the target (schedule it) over refusing? Proposal says refuse (rule 2/3 as
  written: ambiguity is only among subcommands; a non-unique prefix is not
  a subcommand match and falls through to add) — but that means `away c` in
  a folder with target `c` schedules `c`, which may surprise. Owner call.
- Should the ambiguous-command error suggest the closest match(es) by
  length, or always list all candidates? Proposal: always list all.
- Does `away help l` (help with a prefix) resolve the same way? Proposal:
  yes, same resolver, so `away help l` prints list's help.
