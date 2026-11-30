# a bad state file is not treated as empty

Tags: improve-grok47-nov-28
Status: To Do, for TASK-230.

## Why

Ops keeps a small file of my own settings: which tasks I have already seen, which branches I have
linked, the recent repos, the order of the rail. It lives at `%APPDATA%/nvimos/state.json`. If
that file is unreadable, or is not valid JSON, load pretends I have no settings, but it still
points at the real file. The next time anything is saved, a flag, a recent repo, a bit of text,
the empty map is written over the file.

What I lose is not one setting. I lose the whole file: last-seen times, so the inbox fills up
again, branch links, recents, rail order. A truncated write, a crash mid-save, or a hand edit
that left a trailing comma is enough. The app then quietly finishes the damage on the next click
that saves.

## The idea

A file that cannot be read is not an empty settings file. Load still starts the app, so a broken
file does not stop me working, but it does not adopt that file as the one to save into. Saves go
to a new file only after the old one has been kept aside, under a name I can put back, and the
app tells me it did that. A missing file is still a fresh start: there was nothing to keep.

A file that reads as JSON but is not an object is the same case. It is not "no settings".

In short: a broken `state.json` is renamed out of the way and I am told. It is never overwritten
with an empty map. A missing file still starts empty.

## Use cases

I have been using Ops for weeks. `%APPDATA%/nvimos/state.json` holds last-seen times for
`webshop`, a branch link, and three recent repos.

### The file is cut off

A crash left the file ending mid-object. I start Ops. Today the next save writes `{}` and the
weeks of settings are gone. With this change the broken file is renamed beside itself, Ops starts
with empty settings, and a notice says the old file was kept and where it is. I can copy it back
after I fix the JSON.

### The file is missing

A new machine, no `state.json` yet. Ops starts empty and the first save creates the file. Nothing
is renamed, and there is no notice. This is the fresh start, not a recovery.

### I change one flag after a bad load

I toggle line wrap, which saves. Today that save is what destroys the old file. With this change
the old file is already aside, and the save writes only the new file. The aside copy still has
the last-seen times.

## How load and save treat the file

`Prefs.load` in `lib/state/prefs.dart` catches every error from `readAsStringSync` and
`jsonDecode`, and returns `Prefs._(f, {})` with `f` still the real path. The next `_save` writes
that empty map to `f`.

A missing file stays the fresh start: no file, empty map, save creates it. A file that exists but
throws, or that decodes to something other than an object, is moved to
`state.json.bad-<yyyy-mm-dd-HHmmss>` next to it, the in-memory map starts empty, and a notice is
raised that names the aside path. Save then writes a new `state.json` and does not touch the
aside copy. A test writes a truncated file, loads, saves a flag, and expects the aside copy to
still hold the original bytes and the new file to hold only the flag.

## Impact

`Prefs` only, and whatever surface already shows a notice. No change to the shape of a valid
`state.json`.

## Open questions

None. Renaming aside is safer than refusing to start, and safer than parsing what we can and
hoping the rest is intact.
