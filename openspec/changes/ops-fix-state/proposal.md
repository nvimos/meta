# fix a task's state from its checks

Tags: ops
Status: To Do

## Why

A task or a proposal can have all its checks ticked and still say something else: "Trying the
merge view on conflicts made on purpose" shows 9/9 and is still Active, with status Proposed.
Someone has to notice and set the state by hand.

## The idea

When the state of an item disagrees with its checks, its detail panel shows a `fix-state` button.
A click sets the state the checks call for. When the two agree, there is no button.

## What I see and do

I open a finished proposal. Next to its status is `fix-state`; the tooltip says what it will
write, such as "Status: Proposed → Needs Test". I click it, the line in the file changes and the
button goes away. An item whose state is right looks as it does today.

## Open questions

- Which state do all checks ticked call for? A suggestion: `Needs Test`, and `Done` only once
  every `## Verify` check is ticked too.
- Are other mismatches fixed as well: `Done` with open checks, or `To Do` with some ticked?
- A proposal with a task: does one click set both?
- "Auto-fix" here means one click that picks the state. Should it ever happen without a click?

## Not part of this

How the Changes list groups into Active, Draft and Completed stays as it is.
