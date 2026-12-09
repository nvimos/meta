# Ask before work is lost

Tags: ops, git, safety
Status: Done (2026-12-09). Cases 1 to 7 and a later one, rebase (`tasks.md` 2.4), are merged.
Cases 4, 6 and 7 are verified by a verify run on the real app (local backend, Ops `2464a78`); cases
1, 2, 3, 5 and the rebase by widget tests on real git, not in the window. In case 2 the scenario "Nothing was done in the merge" cannot happen: the offer
comes after Finish, which needs every file resolved.
Backlog: TASK-289 (merging), TASK-290 (switching and updating branches), TASK-291 (ignoring).

## Why

Some actions in Ops threw work away without a word: a conflict I had resolved, a version I had
staged, a file git does not track and so cannot give back. Nothing looked wrong at the time; the
loss shows later, when it is too late.

The rule this change holds Ops to: **before something is lost that git cannot give back, Ops names
it and asks, and the answer that is pressed by accident keeps it.**

- Cancel is the default button; Enter, Space and Esc change nothing.
- The question names the files, not only a count.
- If what would be lost changes while the question is open, nothing runs and Ops says what changed.
- Nothing that loses nothing gets a new question.
- A relay too old to say what would be lost never reads as "nothing".

## Merging (Pull request, conflict view)

### 1. Merge again while a merge is waiting — built

I resolve one of two conflicts, close the app, start it the next day and press Merge.

```gherkin
Feature: A waiting merge is not thrown away unasked

  Scenario: Merge again after a restart
    Given a merge of "feature" into "main" stopped on conflicts in "a.txt" and "b.txt"
    And "a.txt" is resolved and added
    And Ops was closed and started again
    When I press Merge for the same branches
    Then I see "A merge of feature is already waiting" with the resolved and unresolved files
    And Cancel is the default button
    And "a.txt" still holds my resolution

  Scenario: Go on with it
    Given that question is open and neither branch has moved
    When I choose "Go on with it"
    Then the conflict view opens as I left it

  Scenario: A branch has moved since
    Given "main" got a commit after the merge was started
    When I press Merge
    Then "Go on with it" is not offered
    And the text says I can still copy from the folder

  Scenario: Start over
    Given that question is open
    When I choose "Start over"
    Then the folder is made anew and my resolutions are gone

  Scenario: More was resolved while the question was open
    Given that question is open
    And "b.txt" gets resolved
    When I choose "Start over"
    Then Ops asks again, naming both files

  Scenario: An older relay
    Given the relay cannot say whether a merge is waiting
    When I press Merge and it would conflict
    Then Ops asks before starting, saying a waiting merge would be thrown away
```

**A failure means** hours of conflict resolution are replaced by fresh conflict markers, with no way
to get them back.

### 2. "Rebase and merge" with a merge open — new

I am resolving conflicts. At finish, `main` has moved, and Ops offers "Rebase and merge". The rebase
throws the open merge away.

```gherkin
Feature: Rebasing does not silently drop resolutions

  Scenario: Rebase offered over a resolved merge
    Given a merge is open in the conflict view with "a.txt" resolved
    And the base branch has moved
    When "Rebase and merge" is offered
    Then the question says the resolutions in "a.txt" are lost
    And Cancel is the default button

  Scenario: Cancel keeps the merge
    Given that question is open
    When I press Esc
    Then the merge is open with "a.txt" still resolved
    And neither branch has moved

  Scenario: Nothing was done in the merge
    Given the open merge has no resolved or edited file
    When "Rebase and merge" is offered
    Then the question is the short one, with no list
```

**A failure means** pressing the button that sounds like "finish my merge" discards the merge I did.

### 3. The conflicts went away — new

The branches changed, so that the merge would now be clean. The conflict view notices when it opens
and abandons the open merge by itself.

```gherkin
Feature: An open merge is only abandoned by itself when it holds nothing of mine

  Scenario: Untouched merge, conflicts gone
    Given an open merge in which no file was resolved or edited
    And the branches now merge cleanly
    When the conflict view opens
    Then the merge is made plain, and a note says the conflicts are gone

  Scenario: Worked-on merge, conflicts gone
    Given an open merge in which I resolved or edited "a.txt"
    And the branches now merge cleanly
    When the conflict view opens
    Then nothing is removed
    And Ops asks, naming "a.txt", whether to keep the merge or merge cleanly

  Scenario: Keep it
    Given that question is open
    When I press Esc
    Then the folder and my edits stay as they are
```

**A failure means** only opening a view deletes my edits; I did not press anything that sounds
destructive.

## Switching and updating branches (Changes, Pull request)

### 4. Checkout and discard — built

I have changes and a new file `notes.txt`. The branch I switch to has a `notes.txt` of its own.

```gherkin
Feature: Discarding says which untracked files it overwrites

  Scenario: The target has my untracked file
    Given tracked files are changed
    And "notes.txt" is untracked here and tracked on "feature"
    When I switch to "feature"
    Then the question lists "notes.txt" as overwritten by discarding

  Scenario: Ignored files and case differences
    Given "build/out.log" is ignored here and tracked on "feature"
    And on Windows "ReadMe.MD" is untracked while "feature" has "readme.md"
    When I switch to "feature"
    Then both are listed

  Scenario: A new file appears while the question is open
    Given the question is open
    And another such file is created
    When I choose to discard
    Then the switch does not run and the error names the file

  Scenario: An older relay
    Given the relay cannot list such files
    When the question opens
    Then it says that it could not check
```

**A failure means** a file git never saw is replaced; neither git nor a stash has a copy.

### 5. Fast-forward over untracked or ignored files — new

I update the branch I am on. What comes in tracks a file I have lying around untracked.

```gherkin
Feature: Fast-forward says which untracked files it overwrites

  Scenario: Fast-forward and discard
    Given tracked files are changed
    And "notes.txt" is untracked here and tracked upstream
    When I fast-forward the checked-out branch and the question opens
    Then it lists "notes.txt" as overwritten

  Scenario: Fast-forward with a clean tree and an ignored file
    Given no tracked file is changed
    And "build/out.log" is ignored here and tracked upstream
    When I fast-forward
    Then Ops asks first, naming "build/out.log"
    And Cancel leaves the branch where it was

  Scenario: A branch that is not checked out
    Given "feature" is not checked out
    When I fast-forward it
    Then no file is touched and nothing is asked
```

**A failure means** pressing an "update" button, which reads as harmless, destroys a local file such
as a settings file that is ignored here and committed upstream.

### 6. Switching with no tracked changes — new

My tree looks clean. An ignored file here is tracked on the other branch; git overwrites ignored
files without asking.

```gherkin
Feature: A switch never overwrites an ignored file unasked

  Scenario: Clean tree, ignored file in the way
    Given no tracked file is changed
    And "local.cfg" is ignored here and tracked on "feature"
    When I switch to "feature"
    Then Ops asks first, naming "local.cfg"
    And Cancel is the default and changes nothing

  Scenario: Nothing in the way
    Given no untracked or ignored file exists on "feature"
    When I switch to "feature"
    Then it switches with no question

  Scenario: Stash and checkout
    Given tracked files are changed and "local.cfg" is in the way
    When I choose "Stash and checkout"
    Then the question has already said that a stash does not keep "local.cfg"
```

**A failure means** an ignored file (often secrets or local settings, the files with no other copy) is
replaced and nothing ever mentions it.

## Ignoring files (Add and Ignore)

### 7. Ignore and untrack with a staged version — built

I staged a version of `a.txt`, changed the file again, then chose "ignore and untrack".

```gherkin
Feature: Untracking asks before it drops a staged version

  Scenario: The staged version differs from the commit and the disk
    Given "a.txt" has a staged version that is neither the committed nor the current one
    When I ignore and untrack it
    Then I see "Drop the staged version?" naming "a.txt"
    And Cancel changes nothing, the ignore file included

  Scenario: Staged and then deleted
    Given "gone.txt" was changed, staged and deleted
    When I ignore and untrack it
    Then it is named in the question

  Scenario: Nothing would be lost
    Given the staged version equals the commit or the file on disk
    When I ignore and untrack
    Then it happens with no question

  Scenario: Staged again while the question is open
    Given the question is open
    And "a.txt" is staged again
    When I confirm
    Then nothing happens and an error says why
```

**A failure means** the only copy of the staged text is gone; the file on disk is something else.

## Not in this change

- undoing a loss afterwards (`ops-undo-discard` is that idea)
- asking before things git can give back

## What a test of these has to show

Real git and real files: set up the loss, run the action the way the app runs it, and check the bytes
on disk or in the index afterwards. A test that only checks that a dialog appears does not show that
Cancel keeps anything.
