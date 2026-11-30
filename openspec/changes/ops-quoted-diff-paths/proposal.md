# quoted paths in diffs and hunk patches

Tags: improve-grok47-nov-28
Status: To Do, for TASK-228.

## Why

A file whose name has a space, or a character outside plain ASCII, is a normal file. Git's default
`core.quotePath` prints that name in quotes, with spaces and odd bytes escaped, whenever it writes
a diff header. Ops reads those headers as if the path were always the raw text after `a/` and `b/`.
The match fails, the path is stored as empty, and every hunk of that file is filed under a blank
name.

What I see is a diff that does not belong to the file I changed. Staging a hunk, unstaging it,
discarding it, or opening the line in the editor then aims at the wrong path, or at no path. The
same hole is on the way back out: a hunk patch is written as `diff --git a/my file.txt` with no
quotes, and `git apply` refuses it. So even a parser that understood the quoted form would still
fail the moment I tried to stage one hunk of `notes/Q3 plan.md`.

The test that claims paths with spaces survive only feeds the unquoted form, so this has been green
while the real git output was never tried.

## The idea

Ops treats a git path as git prints it, in both directions.

On the way in, a diff header is read with git's quoting rules: a quoted path is unquoted, octal
escapes become the bytes they stand for, and a rename's `a/` and `b/` sides are both recovered.
The hunks that follow belong to that path. The same reading is used in the local backend and in
the relay, because both parse `git diff` text.

On the way out, a hunk patch quotes a path that needs quoting, in the form `git apply` accepts, for
stage, unstage, and discard. A path that needs no quoting is written as it is today.

In short: a file named `notes/Q3 plan.md` shows up under that name, and staging one hunk of it
applies to that file. A plain name such as `lib/cart.dart` is unchanged.

## Use cases

The project is `webshop`. I am in the Changes mode. Two files are dirty: `lib/cart.dart`, and
`notes/Q3 plan.md`, which has a space in the name.

### I open the file with a space

I select `notes/Q3 plan.md`. Today the header does not match, so the pane either shows no path or
attaches the hunks to a blank one. With this change I see the file's own name and its hunks, and
Open in Neovim opens `notes/Q3 plan.md` at the line I am on.

### I stage one hunk of that file

The file has two hunks. I stage the first. Today the patch is built with an unquoted path, and
`git apply` fails, so the hunk stays unstaged and I get an error that does not mention the space.
With this change the patch is quoted the way git quotes it, the hunk moves to the staged side, and
the second hunk stays unstaged.

### A rename, and a name git escapes

I rename `notes/Q3 plan.md` to `notes/Q4 plan.md`, and I also touch a file whose name has a
non-ASCII character. Both headers come back quoted. Both files keep their real names in the list,
and a hunk of either one can be staged.

### A plain name

I stage a hunk of `lib/cart.dart`. The header was never quoted. The patch looks as it does today,
and the hunk stages. Nothing about the common path changes.

## How git prints and reads a path

Git quotes a path in a diff header when `core.quotePath` is true, which is the default. The header
is then `diff --git "a/notes/Q3 plan.md" "b/notes/Q3 plan.md"`, and the `---` / `+++` lines are
quoted the same way. A byte that is not printable is an octal escape inside the quotes. `git apply`
accepts that same quoted form in a patch it is given.

### Reading

`parseDiff` in `lib/local/diff_parse.dart` and `nvimos.diffparse` in the relay (`lua/nvimos/diffparse.lua`)
both match only `^diff --git a/(.*) b/(.+)$`. A quoted header does not match, so `path` stays empty
(Dart) or nil (Lua). The `---` / `+++` lines are the same unquoted pattern, so they do not repair
it. Both parsers unquote, including the octal escapes, and take the path from the `b/` side, the
old path from the `a/` side. A test feeds a quoted header with a space and one with an octal
escape, and expects the real path. The existing "paths with spaces" test stays, and gains the
quoted form it does not cover today.

### Writing

`LocalBackend._hunkPatch` writes `diff --git a/$oldPath b/$path` and `--- a/$oldPath` / `+++ b/$path`
with no quoting. It uses the same quoting as the reader, so a path that arrived quoted goes back
quoted. A test builds a hunk patch for `notes/Q3 plan.md` and checks the header is quoted, then
applies it with `git apply` in a temp repo. The relay's patch builder, if it writes headers itself,
gets the same rule; if it reuses the raw header from `keep_raw`, that header is already quoted and
must be kept, not rebuilt unquoted.

## Impact

The diff parser in the frontend and the relay, and the hunk patch in the local backend. Stage,
unstage, discard hunk, and open-at-line for any path git quotes. Plain paths are unchanged.

## Open questions

None. The quoted form is git's own, and `git apply` already accepts it.
