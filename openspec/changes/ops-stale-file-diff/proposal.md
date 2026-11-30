# a refresh must not paint the previous file's diff

Tags: improve-grok47-nov-28
Status: To Do, for TASK-229.

## Why

In the Changes mode I click a file while a refresh is still fetching the diff of the file I had
open. The refresh remembers which file it started for, but the only thing it checks when the
answer comes back is a generation counter that a click does not bump. So the answer for the old
file is stored as the diff of the file I just selected.

What I see is the wrong hunks, under the right name, for a moment, and sometimes until I click
again. I can stage a hunk I think belongs to the file I am looking at. The delayed load that a
click starts will usually replace it, but only after it returns, and a second refresh can race
the same way.

## The idea

A diff that comes back is shown only if it is still the diff of the file that is selected, on the
side that is selected. A click, and a refresh that moves the selection, both count as "this answer
is no longer the one on screen". The generation counter can stay for "a newer refresh replaced
this one". The file and the side are checked as well, because a click changes those without
starting a new refresh.

The pane shows nothing, or the diff the click's own load already put there, rather than another
file's hunks. A refresh that finishes for the file I am still on paints as it does today.

In short: the diff on screen is always the selected file's diff, or it is empty while that diff
is on its way. It is never the previous file's.

## Use cases

The project is `webshop`. I am in the Changes mode. `lib/cart.dart` and `lib/tax.dart` are both
modified. I have `lib/cart.dart` selected, and its diff is on screen.

### I click another file while a refresh is in flight

A refresh starts, still aimed at `lib/cart.dart`. Before it returns I click `lib/tax.dart`. Today
the cart diff can land in the pane after the click, labelled as tax. With this change the cart
answer is dropped, because cart is no longer selected. I see either an empty pane or the tax diff,
once the click's own load returns. I never see cart's hunks under tax's name.

### I stay on the file

A refresh starts for `lib/cart.dart` and I do not click away. The answer comes back and the pane
updates, as it does today. A newer refresh that started after this one still wins, so a slow
answer cannot overwrite a newer one.

### The refresh itself moves the selection

The file I had selected disappears from the list (I committed it from another window). The refresh
picks the next file and then fetches its diff. That fetch is for the file it just selected, so it
may paint. An answer fetched for the file that vanished may not.

## How the selection and the refresh share one slot

`ChangesState._reconcile` in `lib/state/changes.dart` awaits `diffFile(selected, staged: selectedStaged)`
and, when the future returns, writes `diff` if `gen == _gen`. `select()` sets `selected` and
`selectedStaged`, clears `diff`, and starts `_loadDiffSoon`. It does not bump `_gen`. So a
reconcile that started for cart can pass the generation check and assign cart's diff after the
click has already pointed `selected` at tax.

The write is kept only when `gen == _gen` and the path and side that were requested are still
`selected` and `selectedStaged`. The path and side are captured before the await, not read again
from the fields after it. A test drives the two futures out of order: a reconcile for cart, a
select of tax, then the cart future completing, and expects `diff` not to be cart's.

## Impact

`ChangesState` only. The diff request itself is unchanged. What changes is which answers are
allowed to become the pane.

## Open questions

None. Checking the path and the side is enough. Bumping `_gen` from `select()` would also drop
the stale answer, and would drop any other reconcile work that was still in flight; the path
check is the smaller change.
