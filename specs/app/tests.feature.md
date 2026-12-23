# Tests

**Assigned:** David

**Created by:** vydra

**Updated by:** vydra

A lightweight test management module for a small team, in the spirit of
TestRail and Xray: a library of test cases, test plans that group them, and
executions that record one result per case of a plan. Test cases may
reference features or scenarios. The module takes an entire pane, and all of
its data is stored in an Automerge document — no markdown files.

Tests is a plugin in the SpecDriven marketplace, tagged `experimental`. It was built in until 0.1.339.

## S1: A run records one result per case @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a plan with at least one case
- When: the user presses "Start run"
- Then: a run named "Run N — <date>" opens, holding the plan's cases as they
  stand at that moment — cases added to or removed from the plan later leave
  the run alone
- and every case starts untested; each row offers the verdicts untested,
  passed, failed, blocked and skipped, a comment field, and shows who
  recorded the result and when
- and with a row focused, the keys `p` `f` `b` `s` `u` record the verdict
- and the run's progress bar and counts follow — "1/3 run · 1 passed"
- and "Finish run" closes it, asking first when cases are still untested;
  a finished run is read-only until "Reopen"
- and a run outlives its plan: deleting the plan keeps its runs, listed
  under a deleted plan, while deleting a run takes its results with it

## S2: A test case may reference features or scenarios @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Tests tab is open
- When: the user creates a test case with "+ New case" and gives it a title
- Then: the case opens in the pane with a priority chip (low, medium or
  high; medium by default), a "Covers" row and a Markdown body for
  preconditions, steps and expected results
- and "Add reference" offers every feature of the data folder, each
  unfolding to its scenarios with their status glyphs, with a filter field;
  ticking a feature or a scenario adds it as a chip, which links to the
  feature page or the scenario's own page; a chip's ✕ removes it
- and a case may carry many references, or none
- and the body autosaves on the editor's interval, the way a roadmap page
  does, with the same Saved / Unsaved indicator
- and the case library at `/tests/cases` lists every case with its priority,
  what it covers, and its latest result

## S3: A test plan groups test cases @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: some test cases exist
- When: the user creates a plan with "+ New plan" and names it
- Then: the plan opens in the pane with a Markdown description (autosaved),
  the "Assigned" chip when assignments are on, and an empty case table
- and "Add cases" lists the library's cases not yet in the plan; a click
  adds one, and "+ New case in this plan" creates one and adds it
- and the cases keep the order they were added in; ↑ ↓ reorder them and ✕
  removes one from the plan without deleting it from the library
- and deleting a case from the library removes it from every plan
- and the plan list at `/tests` shows each plan's case count, assignee,
  latest run and that run's progress, and the ten most recent runs of all
  plans below

## S4: Test data lives in one Automerge document, not in markdown @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the setting is on
- When: the first test case or plan is created in a data folder
- Then: the module's document is minted under
  `.specdriven/automerge/testing/project/` — a `docid`, a snapshot and
  change chunks — and no `.md` file is written anywhere
- and the sync tick commits and pushes those chunks like any other saved
  change
- and merely opening the Tests tab in a folder that has no test data writes
  nothing
- and two people who each start using the module before either has pushed
  still end up with one document: the document's first change is identical
  on every machine, so their chunks merge on the next pull instead of
  forking into two lineages

## S5: Test management is controlled by a switch in user settings @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Tests plugin is not installed, or is switched off in Settings → Plugins
- When: the user looks at the sidebar
- Then: there is no Tests tab, and nothing in the app asks for test data
- When: the user installs it from the marketplace, or switches it on
- Then: a Tests tab appears beside Specs (and Roadmap and Tasks, when those
  are on), with a Tests link in the collapsed rail and `g e` as its shortcut
- and turning it off again hides the tab; a tests view that is open leaves
  the pane and the app goes home. Test data already recorded stays in the
  data folder untouched
- and the server refuses the module's requests while the switch is off, not
  just the UI

## S6: Tests views have urls and find their way into search @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Tests plugin is on
- When: the user opens `/tests`, `/tests/cases`, `/tests/cases/<id>`,
  `/tests/plans/<id>` or `/tests/runs/<id>`
- Then: that view opens with the sidebar on the Tests tab, the window title
  names it, and Back / Forward move between views; an id that names nothing
  shows a note with a way back to the list
- and every row's ⋯ menu offers Rename, Copy link and Delete, the way
  roadmap pages do
- and the command palette opened from the Tests tab searches plans, cases
  (title and body) and runs by name, in that order, and opens the one picked
- and the reload tick refreshes the module from the data folder, except
  while a case or plan editor holds an unsaved draft

## S7: The latest run speaks for a case @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a plan run more than once
- When: the user looks at the plan, the case library or a case
- Then: each case shows the result from the most recent run that included
  it — a case left out of the latest run keeps the verdict of the run before
- and the plan's row and the sidebar's plan entry show the latest run's
  progress
- and a case's page names the plans it is in and its latest result, linking
  to that run

## S8: An app that had Tests on installs it from the marketplace @v1 [proposed]

- Given: Tests was on — in a folder's plugins, or by the "Test management" switch from before plugins — and the app no longer has Tests built in (after 0.1.339)
- When: the app starts and finds Tests is not installed
- Then: it installs Tests from the SpecDriven marketplace, though it is tagged `experimental` there, and Tests is on where it was
- and the cases, plans and runs in the data folder are the ones it had
- and it does so once: a Tests removed from Settings → Plugins stays removed
- and a start that cannot reach the marketplace, or finds no Tests in it, installs nothing, says so in the log, and tries again next start
- and an app that never had Tests on installs nothing: it is there to install from the marketplace, and a folder with test data no longer switches it on by itself
- and the hosted app has no Tests, as it runs no server half of a marketplace plugin; the test data stays in the data folder
- and the demo installs it for a visitor to switch on

[test: Tests on from when it was built in is installed though its row is tagged experimental, and only there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L213 ]
[test: a marketplace that cannot be reached, or a failed install, means another try next start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L122 ]
