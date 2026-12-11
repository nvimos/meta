# Merge view trials: how Meld, Mergiraf and Ops handle conflicts made on purpose

Rounds 1 and 2, 2026-12-10. Fixtures: `tool/merge_fixtures.dart` on branch `PR-merge-view-trials`
(18 repositories, each `main` and `feature` conflicting one known way, with the right result written
by hand). Meld 3.22 (`%LOCALAPPDATA%\Programs\Meld`), Mergiraf 0.16.3. Round 2's six cases were
proposed by Vibe (Mistral) as likely to break a merge view.

## Results per fixture

`Ops` = can the merge view's buttons reach the right result (`test/merge_view_trials_test.dart`),
after the fixes below. `Mergiraf` = `mergiraf merge` alone. `Meld` = opened with `--auto-merge` on the
base, only the four tried by hand.

| fixture          | what                                          | Ops   | Mergiraf        | Meld (auto-merge)    |
|------------------|-----------------------------------------------|-------|-----------------|----------------------|
| same-line        | both change one line                          | yes   | conflict        | -                    |
| both-add         | two getters added at one spot                 | yes   | merged, one line| -                    |
| change-delete    | ours changes a line theirs deletes            | yes   | conflict        | -                    |
| adjacent         | b and d changed side by side                  | yes*  | conflict        | conflict, (??) marks |
| apart            | the same, with a line between                 | yes   | conflict        | -                    |
| delete-edit      | file deleted on one side, edited on the other | yes   | conflict        | -                    |
| crlf             | CRLF on one side, an edit on the other        | yes*  | right           | -                    |
| yaml             | neighbouring keys changed                     | yes*  | right           | right, by itself     |
| json             | both add a key (the comma)                    | no†   | right           | -                    |
| far-apart        | two conflicts 300 lines apart                 | yes   | conflict        | -                    |
| several-files    | one conflict, two safe files                  | yes   | conflict        | -                    |
| no-final-newline | theirs drops the final newline                | yes*  | conflict        | -                    |
| repeated-lines   | the same line five times                      | yes   | (git merged)    | -                    |
| delete-vs-insert | delete against insert before                  | yes*  | conflict        | right, by itself     |
| add-add          | both add new.txt                              | yes   | conflict        | -                    |
| literal-markers  | conflict markers as file text                 | yes   | conflict        | markers kept as text |
| eof-both         | both ends of the file change                  | yes   | conflict        | -                    |
| split-line       | ours splits a line, theirs renames in it      | no†   | conflict        | -                    |

`*` only after a fix of round 1 or 2. `†` marked as needing a structural merge or a hand edit.

## What Meld showed

The pictures are ASCII drawings of the screenshots: three panes side by side, `!` a line
Meld draws red (conflict), `~` blue (changed), `+` green (added), `->` `<-` its take
arrows and `x` its remove button. They show the first, letter-sized fixtures; the fixtures
are small projects now.

### Opened the old way: the file with git's markers in the middle

Ops started Meld as `meld --output=<file> <ours> <file> <theirs>`. The middle pane is the working
file with git's conflict markers in it; Meld treats them as text, so resolving means deleting
`<<<<<<<`, `=======` and `>>>>>>>` by hand.

*Meld, adjacent, markers in the middle*

```text
 ours                     the file (git's markers)         theirs
 a                        a                                a
!B                     -> <<<<<<< HEAD                  <- !b
!d1                      !B                                !d2
 e                       !d1                                e
                         !=======
                         !b
                         !d2
                         !>>>>>>> feature
                          e
```

On `literal-markers` this is worse: the file's own marker-like text and git's markers look the same.

*Meld, literal markers, markers in the middle*

```text
 ours                     the file (git's markers)         theirs
!before ours           -> <<<<<<< HEAD                  <- !before theirs
 <<<<<<< HEAD            !before ours                       <<<<<<< HEAD
 sample                  !=======                           sample
 >>>>>>> other           !before theirs                     >>>>>>> other
 after                   !>>>>>>> feature                   after
                          <<<<<<< HEAD    <- file text
                          sample
                          >>>>>>> other   <- file text
                          after
```

*Meld, delete against insert, markers in the middle*

```text
 ours                     the file (git's markers)         theirs
 a                        a                                a
 z                     <- !<<<<<<< HEAD                 <- !new1
                         !=======                          !new2
                         !new1                             !n
                         !new2                              z
                         !n
                         !>>>>>>> feature
                          z
```

*Meld, yaml, markers in the middle: one conflict of two neighbouring keys*

```text
 ours                     the file (git's markers)         theirs
 name: ops                name: ops                        name: ops
!width: 100            -> !<<<<<<< HEAD                 <- !width: 80
!theme: dark             !width: 100                       !theme: light
!font: mono              !theme: dark
                         !font: mono
                         !=======
                         !width: 80
                         !theme: light
                         !>>>>>>> feature
```

### Opened as git's mergetool does: the base in the middle, `--auto-merge`

`meld --auto-merge --output=<file> <ours> <base> <theirs>`: Meld merges what it can itself and marks
only real conflicts with `(??)` lines.

*Meld auto-merge, adjacent: only the real conflict is marked*

```text
 ours                     base + clean changes             theirs
 a                        a                                a
!B                  -> x !(??)b                       x <- !b
!d1                      !(??)d                            !d2
 e                        e                                e
```

It merged the YAML fixture completely, finer than git's diff3 (which made one conflict of two
neighbouring keys):

*Meld auto-merge, yaml: merged by itself*

```text
 ours                     base + clean changes             theirs
 name: ops                name: ops                        name: ops
 width: 100               width: 100                x <- ~width: 80
~theme: dark        -> x ~theme: light                      theme: light
 font: mono              +font: mono                x
```

And it got `delete-vs-insert` right (Ops' combine did not, in round 2's first run):

*Meld auto-merge, delete against insert*

```text
 ours                     base + clean changes             theirs
 a                        a                                a
 z                     x +new1                              new1
                         +new2                              new2
                          z                             <- +n
                                                            z
```

`literal-markers` with auto-merge: the file's own marker text stays text, as it should.

*Meld auto-merge, literal markers*

```text
 ours                     base + clean changes             theirs
!before ours        -> x !(??)before                  x <- !before theirs
 <<<<<<< HEAD             <<<<<<< HEAD                     <<<<<<< HEAD
 sample                   sample                           sample
 >>>>>>> other            >>>>>>> other                    >>>>>>> other
 after                    after                            after
```

## What Ops took from them

1. **Combine line by line** (Alt+C, round 1; lined up with the base in round 2). diff3 makes one
   conflict of neighbouring changes, and "take both" then copies each side's old copy of the lines
   only the other side changed. Meld's auto-merge resolves such regions line by line; combine does
   the same inside a conflict, as a suggestion the user can undo.
2. **The final newline** (round 1). The view always ended the result with a newline; a side that
   removed it got it back.
3. **CRLF** (round 2). The view wrote every result with `\n`, turning a Windows file's line endings
   over. Mergiraf's answer showed the right merge keeps the side's CRLF; so does Ops now.
4. **Meld on the base with `--auto-merge`** (round 2), as git's mergetool setup does, in place of the
   file with markers.
5. **What stays for Mergiraf**: the JSON comma and the split line need a structural merge (Mergiraf
   got JSON and YAML right, and merged the two getters semantically, though onto one line). The view
   already offers Mergiraf's answer as a suggestion when it has one.

## Not done yet

- Ops' own window on these fixtures (the panes, the bands, Alt+C, Open in Meld from the view): the
  state is tested, the window is not.
- Vibe's other cases: binary files, symlinks, a rename on one side, CRLF through `.gitattributes`,
  a reformatted side.
