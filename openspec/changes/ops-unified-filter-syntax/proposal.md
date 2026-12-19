# ops: one filter syntax across every input

Status: Approved (Project Director, 2026-12-19). Milestone: release26-final-spring. Its tasks are in
`tasks.md`.

## Why

The Tasks mode filter (commit `7062b64`, backlog TASK-417) gained a richer syntax: plain
substrings, regular expressions, brace ranges (`TASK-{407..413}`), glob wildcards and
`OR`/`AND`/`NOT` with parentheses. Every other text filter in the app still takes only a plain
substring, so the same query behaves differently depending on where it is typed. That is surprising
and makes the advanced syntax useless outside Tasks mode.

## The idea

Reuse the compiled matcher from `lib/query_filter.dart` (`compileQueryMatcher`) in every filter
input:

- Tasks mode: already done (task 1).
- History: subject, author and hash.
- Branch picker: branch names.
- Repos / Directories: folder paths.
- Add Ignore: file paths.
- Local browser: repository paths.
- Settings: setting text, keeping the existing word-prefix behaviour as a fallback so prefix
  searches such as `Dist TOOL` keep working.

Each filter compiles the query once on change and tests the item's search text with the matcher,
so empty input still matches everything and an invalid expression falls back to a substring test.

## Use cases

Typing `TASK-{407..413}` in any filter that contains task ids narrows the list the same way.
Typing `foo|bar` or `(foo OR bar)` works in the History subject filter, the branch picker and the
folder filters. Settings keeps `Dist TOOL` -> tooltips and also accepts `pdf` as a regex.

## Technical

- Shared matcher: `lib/query_filter.dart`, already built for task 1.
- Each state stores a `bool Function(String)` and compiles it in its `setQuery` / `setFilter`.
- Settings keeps `_queryWords` and `tokenize` for highlighting and falls back to the prefix rule,
  so existing behaviour is preserved while advanced syntax is added on top.

## Tasks

1. Tasks mode filter syntax (done, commit `7062b64`).
2. Expand the syntax to every other filter input (done in this change).