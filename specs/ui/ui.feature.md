# UI

**Created by:** vydra

**Updated by:** vydra

- Feature page lists scenarios, up to 8 lines per scenario.
- Scenarios keep the order of the feature file and are numbered by position,
  `S1`, `S2`, … — the number is written into the heading (crud-feature.md
  "Feature file format") and shown ahead of the name ("Number scenarios and
  move them up or down" below). A file written before the numbers is read
  by name, then by version, until it is next saved.
- Published scenarios are shaded differently from un-published, editable scenarios.

Edit scenarios in the editor pane (editor/spec-editor.feature.md "Spec editor
pane").

If a scenario is already published, then it is immutable — apart from its
links to automated tests, which stay editable (traceability.feature.md).

## Main page

- Top of page should say 'Scenario: <scenario name>' Ex: `Feature: Quote Policy`
- Left side should also use abbreviated scenario name, not file name.
- We don't need to display the file name.
- Add `Edit` link next to the feature name which allows editing the feature
  name — the file's `# <name>` heading — not the file name.
  - the edited name is committed and pushed to GitHub
  - the file name stays unchanged, so links to the feature keep working
  - Enter, Save or leaving the field saves the name; ESC or Cancel closes it
    unsaved
  - a background sync never closes the field or drops what is typed in it

Sync button (immediate data reload), disabled with a progress label while
running. No "Syncing…"/"Synced" status update at the bottom of the page.

Publish button: same style and behavior as the Sync button (disabled with a
progress label while running). No "Published" status update at the bottom of
the page.

## Scenario List

- render scenario body as Markdown preview; up to n lines
- make the number of Markdown lines to render for each scenario in list configurable in Settings

## Feature entry menu

Each feature entry in the left pane has a drop down menu (a `⋯` button,
visible on hover) with `Rename`, `Edit display name`, `Move up`, `Move down`,
`Move to folder…`, `Copy link` and `Delete` — all on the menu itself, with
no submenu, in that order. Every row's `⋯` in the sidebar — a folder's, a scenario's, a roadmap
page's, a test plan's — keeps the same order: name, place, share, derive,
delete.

- `Rename` renames the underlying file.
  - Only the file name to the left of the dot is shown and edited; the
    `.feature.md` extension is hidden and always kept. The folder is kept too.
  - The rename is a `git mv`, committed and pushed.
  - The feature's url follows the file name, so links to the old name go stale.
  - The feature name (the `# <name>` heading) is untouched — renaming that is
    `Edit display name`, or the Edit link on the main page.
- `Edit display name` edits the feature name — the `# <name>` heading the
  tree and the page show — in a dialog filled with the current name.
  - The heading is rewritten, committed and pushed; the file name and the
    feature's url stay the same.
  - A blank name is not saved.
- `Move to folder…` offers the list of folders and moves the file into the
  chosen one — the same `git mv` as dragging it there (folders.feature.md).
- `Copy link` puts the feature's url on the clipboard (navigation.feature.md
  "share a link").
- `Delete` deletes the feature file after a confirmation — a `git rm`,
  committed and pushed.
- ESC or a click anywhere else closes the menu.
- Folder rows carry a `⋯` menu of their own — folders.feature.md.

## Folders

Features can be organized into folders — see folders.feature.md.

## Sidebar resize

A deep folder hierarchy needs more room than the default left-pane width.

- The divider between the left pane and the editor is draggable; dragging it
  resizes the left pane.
- The width is clamped: the pane can never collapse away nor swallow the
  editor.
- Double-clicking the divider restores the default width. The divider is
  focusable, and arrow keys nudge the width.
- The chosen width is remembered on the device (browser/app storage), like
  the theme — a per-device preference, not shared team state.

## Select scenarios via up and down keys

- Highlight selected scenario
- Edit on Enter key press

## Dialogs

Applies to every dialog (Settings, the merge conflict dialog, prompts and
confirmations, and any future dialog).

- While a dialog is in the foreground, Tab and Shift+Tab must only move focus
  between the fields inside that dialog. Focus wraps from the last field back to
  the first, and from the first back to the last.
- Focus must never reach elements behind the dialog while it is open.
- On open, focus moves into the dialog; on close, focus returns to the element
  that opened it.
- Native browser prompts and confirms are never used — creating a feature or
  folder, renaming a file, and every delete confirmation are in-app dialogs.
  (The desktop runtime has no `prompt()` at all —
  desktop-app.feature.md.) Prompts submit on Enter and can't submit
  empty; delete confirmations carry a solid-red destructive button.
- Dialogs can stack — a delete confirmation above the scenario editor
  pane, or above another dialog.
  Tab cycles only the top dialog, and ESC closes only the top dialog.
- A click outside a dialog closes it, but only when both the press and the
  release land outside. Selecting a field's text by dragging past the
  dialog's edge (the Confluence parent page url, say) leaves the dialog
  open; it closes only on Cancel, ESC or a real click outside.

[test: a click outside the dialog closes it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/backdropDismiss.test.ts#L21 ]
[test: selecting a field's text by dragging out of the dialog keeps it open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/backdropDismiss.test.ts#L25 ]
[test: a drag from outside that ends inside the dialog keeps it open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/backdropDismiss.test.ts#L31 ]
[test: a stray click with no press before it keeps the dialog open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/backdropDismiss.test.ts#L35 ]

## Scenario editor

> Superseded for the editor's chrome by editor/spec-editor.feature.md "Spec
> editor pane": the editor is a pane in the feature's slot, not a dialog — not
> resizable, no "esc to exit" note. The field rules below (title, version,
> Draft, Delete, published read-only, ESC in a ✎ row) still apply; Delete
> lives in the pane's `⋯` menu, and Propose and Publish in its status chip.

- Name must be the title of the pane
- Must be resizable
- Scenario body must contain an embedded Markdown Editor
- The editor's table button opens a dialog over the scenario's markdown
  tables (editor/table-editor.feature.md)
- ESC key to get back to Scenario screen.
- The version is never user editable; it is shown read-only and assigned by
  the app.
- A new scenario takes the next version for the name it is given: one past the
  highest version already carrying that name, or v1 when the name is new.
  Retyping the name in the pane re-derives the version.
- Editing an existing scenario keeps the version it was already assigned.
- A `Draft` checkbox marks the scenario a draft: saved in the app but kept out
  of the `.feature.md` (crud-feature.feature.md "Scenario status"). It is
  editable for a new scenario and for an existing draft; the status moves one
  way, so once a scenario has been saved as proposed the checkbox is disabled.
- A new scenario — including the next version of a published one — starts with
  `Draft` checked. Autosave (editor-autosave.feature.md) writes the open pane
  out on its own, and only the user unchecking the box proposes the scenario
  into the `.feature.md`.
- Draft scenarios show a `draft` badge on their cards.
- A `[proposed]` scenario has a `Delete` button: after a confirmation, the
  scenario is removed from the feature. The removal is saved like any edit —
  auto-saved locally and pushed by the reload cron.
- A draft has the same `Delete` button, so a scenario autosave has placed can
  always be taken back out. A draft is deleted from the app's document rather
  than by saving the feature without it (automerge-store.feature.md), because
  the `.feature.md` never held it; the reload cron pushes that deletion like
  any other save. Delete appears once the scenario is part of the feature —
  a pane on a scenario that has never been saved has nothing to delete, and
  `<` or ESC is the way out of it.
- Published scenarios have no Delete button — they are immutable. Their name,
  version, body and scenario table are read-only; only the Automated tests
  field can be changed (traceability.feature.md), and there is no save button
  at all — those links are autosaved locally and pushed on Sync.
- ESC inside a field that is editing one row in place (the ✎ on a test link)
  backs out of that row; a second ESC leaves the pane.

## Merge conflict dialog

A publish that hits a merge conflict (crud-feature.feature.md "Publish
feature with merge conflict") opens a dialog — not a strip appended to the
feature page, where a long feature pushes the resolutions out of sight.

- The dialog is sized to the window and resizable; it never grows with the
  feature.
- `Yours` and `Theirs` sit side by side, each scrolling in its own pane. A
  file that does not exist on the remote says so instead of showing an
  empty pane.
- Below them, a `Manual edit` box, pre-filled with yours, that can also be
  reset to either side.
- The three resolutions — `Accept yours`, `Accept theirs`, `Publish manual
  edit` — are pinned at the bottom and always visible, no matter how long
  the two sides are. They disable with a progress label while one runs.
- `Cancel`, ESC, or a click outside closes the dialog without resolving. The
  unfinished merge stays in the repo (git-operations.feature.md), so
  Publish brings the same choices back.

## Settings

A settings page in the editor pane, at `/settings` — not a dialog, which was
too small (user-info-settings.feature.md "open Settings"). Its sections are
listed on the left: General, Git & GitHub, Sync, Specs, Project management
and Workflow. Settings are saved to the settings file
(`.specdriven/settings.yaml`, app-start.feature.md) the moment a control
changes; there is no Save button. The plugins have their own page
(app/plugins.feature.md).

- Autosync: a sliding switch, on by default, with the autosync frequency in
  seconds below it while it is on. Off stores a frequency of 0, which stops
  the automatic pull/push.
- Appearance: System, Light or Dark. Applied immediately and remembered on
  the device (browser/app storage), not in the settings file — theme is a
  per-device preference, not shared team state. "System" follows the OS.
- ESC or the ✕ in the page header goes back to what was open before.

## Design system

Warm, minimal, Claude-like. All colors flow through CSS tokens in
`src/frontend/index.css` — components never hardcode a color, so both themes
come from one token block.

- Surfaces: ivory app canvas, oat sidebar, white cards (light); warm
  charcoal equivalents (dark).
- Accent: terracotta. Primary buttons are filled terracotta; secondary
  buttons are quiet outlines; sidebar actions stay muted.
- Type: serif display faces for feature/scenario/dialog titles (Source
  Serif 4), Inter for UI text, JetBrains Mono for code and file names. The
  fonts ship with the app — no network fetch, so the desktop app renders
  identically offline.
- Published scenarios keep their distinct shading: a parchment wash.
- Focus is always visible: accent rings on fields, focus outlines on
  controls.

## S1: Add A Scenario Button @v1 [published]

**Created by:** jmeowmeow

**Updated by:** jmeowmeow

* With a feature file editor open, the button to add a scenario should always be visible. The button should be located with respect to the editor window viewport.

## S2: Add A Scenario Button @v2 [proposed]

With a feature open, a scenario is added from the page header, which is
pinned above the list so the action is always in view: a `+` icon button
beside the description and `⋯` actions (tooltip "New scenario", key `c`),
or `New scenario below` in a card's `⋯` menu, which inserts the new
scenario right after that card. There is no button at the end of the list.
Either way a small dialog asks for the name, and the new scenario opens in
the editor pane as a draft. It is saved the moment it opens — with an empty
body if nothing has been typed yet — so naming a scenario is enough to add
it.

[test: newScenarioDraft is a new draft under the cleaned name, at insertAt when given : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L55 ]
[test: saves the named draft right away, with an empty body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioEditorDraft.test.tsx#L158 ]

## S3: Auto-save commits say what changed @v1 [proposed]

- Given: the reload tick finds edits the app saved locally — a scenario edited in Folders, say, or a new notebook entry
- When: it commits and pushes them
- Then: the commit's title names the feature or page and the scenarios behind the change — `Edit Folders: Move a feature`, `Add scenario to Folders: Delete a folder`, `Edit notebook entry: Which SDD will win ?`
- and a save that touched several files counts them in the title — `Edit 3 features: Folders, UI, Plugins`, `Edit 2 features, 1 notebook entry` — with one body line per file saying what happened to it
- and the body ends with `Auto-saved by SpecDriven`, so auto-save commits stay easy to find in the log

The title is worked out from the files themselves, by reading each changed spec as HEAD has it and as the disk has it now: no model is asked, so it costs nothing, works offline and reads the same on every git engine. A title never runs past 72 characters; names that do not fit are counted instead. The app's own `.specdriven/` documents ride along in the commit but are never what the title talks about. Should the summary fail for any reason the save still goes through, under the old `Auto-save scenarios`.

[test: an edited scenario names the feature and the scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L30 ]
[test: scenarios only added say so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L38 ]
[test: scenarios only removed say so, plural when several : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L47 ]
[test: a scenario that went from proposed to published is a publish : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L55 ]
[test: mixed changes are an edit listing every scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L63 ]
[test: a change above the first scenario is a description edit : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L72 ]
[test: a renamed feature with nothing else changed is a rename : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L81 ]
[test: a new feature file is an add, a gone one a delete : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L89 ]
[test: a feature without a heading is named after its file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L98 ]
[test: a feature gone from one path and new at another is a move : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L105 ]
[test: a page is called what its folder calls it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L116 ]
[test: a page without a heading is named after its file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L129 ]
[test: a folder display name names the folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L135 ]
[test: a markdown file outside the special folders is saved by path : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L182 ]
[test: several features list their names : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L188 ]
[test: several kinds are counted, with the names in the body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L204 ]
[test: the same verb everywhere keeps it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L233 ]
[test: names stop at the title limit with a count of the rest : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L241 ]
[test: a single name too long for the title is cut : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L252 ]
[test: the app's own folder is not what changed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L262 ]
[test: files not read are saved by path; only such files make a plain save : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L271 ]
[test: nothing but the app's own documents is said so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L277 ]
[test: no files at all keeps the old title : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L282 ]
[test: reads modified, untracked, renamed and quoted entries : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L288 ]
[test: the auto-save commit names the feature and the scenarios that changed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/reload.test.ts#L181 ]

## S4: Feature Text Scroll Pane @v1 [published]

**Created by:** jmeowmeow

**Updated by:** jmeowmeow

The detail view for a feature file should provide a scroll pane for the feature text, rendering Markdown to HTML, and providing specd for the scenario cards and the "add a scenario" button.

## S5: Feature Text Scroll Pane @v2 [published]

**Created by:** vydra

**Updated by:** vydra

The free markdown between the feature heading and the first scenario (the
feature description) renders as Markdown — same pipeline as scenario bodies —
in its own pane on the feature page:

- The pane has its own scrollbar and scrolls independently of the scenario
  list.
- The pane is never taller than a third of the screen; a longer description
  scrolls inside the pane instead of pushing the scenario list off screen.
- A short description hugs its content — a one-line description does not
  reserve a third of the screen.
- The scenario list keeps its own scroll pane below; a tall scenario list
  never squeezes the description pane, and the "add a scenario" button stays
  reachable.

## S6: Hide the editor pane @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

While the coding agent pane is open beside it, the editor column can be hidden
so the pane has the window — the same kind of control the agent pane itself
has, one column to its left.

- The icon sits just left of the coding agent's, in the sidebar header and in
  the collapsed rail, so the two toggles read in the order their panes do —
  editor, then agent pane. It toggles on `\` — the key between `[` and `]`,
  which hide the sidebar and the agent pane. It is in the command palette too,
  listed ahead of the coding agent's commands.
- It is offered only while the coding agent pane is showing as a column. With
  that pane closed there is nothing to give the room to, and on a one-pane
  screen the pane already covers the page — so the icon is absent in both
  cases and the editor always shows.
- Hiding the editor drops its column entirely: the sidebar keeps its width and
  the agent pane takes the rest of the window, past the width limit that
  normally keeps it clear of the editor. The divider between them goes with
  the editor, since there is no longer anything to size against it.
- The choice is remembered on the device (browser/app storage), like the
  sidebar width and the theme — a per-device preference, not shared team
  state. Closing the agent pane brings the editor back without forgetting the
  choice: reopening the pane hides it again.
- Opening a page that lives in the editor pane — Updates from the version
  button, Settings, Plugins, What's new — shows the editor again, as `\`
  would, so the page never opens out of sight behind the agent pane.

## S7: Keyboard shortcuts come from one registry @v1 [proposed]

- Every shortcut is declared once (src/frontend/shortcuts.tsx) and a single
  window listener dispatches from that registry; the cheat sheet (`?`)
  renders the same list
- While typing in a field, single-letter shortcuts never fire; only
  shortcuts marked for fields (such as the search key) do
- A keydown that carries no key at all — what a browser's autofill sends
  into an email or password field — matches no shortcut and is left to the
  field, never an error on the page

[test: a keydown with no key — a browser's autofill — matches no shortcut and throws nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shortcuts.test.tsx#L97 ]
[test: real keys still dispatch — a field keeps single letters, takes shortcuts marked for fields : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shortcuts.test.tsx#L109 ]
[test: single letters stand down in a contenteditable body and behind a false `when` : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shortcuts.test.tsx#L125 ]

## S8: Number scenarios and move them up or down @v1 [proposed]

Scenarios are numbered by their place in the feature file, and the reader
can put them in the order the feature reads best in.

- Given: a feature with proposed and published scenarios
- Then: each card, each row of the sidebar outline and the editor pane's
  head show the scenario's number ahead of its status — `S1` for the first
  scenario in the file, `S2` for the next, and so on — and the file's
  headings carry the same numbers: `## S1: Basic Quote @v1 [published]`
- A draft lives in the document only and has no place in the file, so it
  shows no number; the scenarios around it keep theirs.
- When: the user picks `Move up` or `Move down` from a card's `⋯` menu, or
  presses `⌥↑` / `⌥↓` with a card highlighted
- Then: the scenario swaps places with its neighbour, every number follows
  its new position, the highlight follows the scenario, and the feature is
  saved in its new order like any other edit — the file's headings are
  renumbered, and the next sync tick commits and pushes it
- `Move up` is unavailable on the first scenario and `Move down` on the
  last, and neither while the editor pane is open.
- A published scenario can be moved: its name, version and body are
  untouched, so it stays immutable.
- `New version below` on a scenario opens its next version right after
  it, where the reader looks for it; `New scenario below` on a card, and the
  editor pane's `+` (or `c`), insert after that scenario; the header's `+`
  adds at the end.
- A scenario moved in the file by hand — a heading cut and pasted on GitHub,
  say — is read in its new place on the next sync tick, and renumbered; the
  numbers themselves are a label for the order, not the order, so a heading
  whose number was edited by hand stays where it is.
- Two teammates moving scenarios at the same time end with one order on
  every peer: the last move wins, and the merge of a pull never undoes a
  move (the side that moved a scenario keeps its order, ours when both did).
- Moving changes no scenario's identity: links to a scenario, by name and
  version, keep resolving.

[test: a numbered file keeps the order of its headings, and the number is not part of the name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L78 ]
[test: the numbers are a label for the order, so position wins over a hand-edited number : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L84 ]
[test: a file written before the numbers reads by name, then version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L94 ]
[test: serialize renumbers by position and is a fixed point on numbered text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L105 ]
[test: the numbers option off writes the legacy form in the legacy order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L121 ]
[test: a text of drafts alone — the editor's wire form — keeps its order too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L125 ]
[test: a status rewrite keeps the position prefix : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L131 ]
[test: a name that itself begins with a number prefix round-trips through a numbered heading : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L139 ]
[test: orderSpecs sorts by rank, unranked last, then name and version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L152 ]
[test: an imported document ranks its specs in file order and projects them numbered the same way : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L163 ]
[test: a document from before the ranks orders by name until a reconcile stamps it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L170 ]
[test: reconcile stamps the target's order as ranks, and a move stamps the feature, not its scenarios : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L179 ]
[test: a draft keeps its place among the scenarios across a markdown-derived reorder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L200 ]
[test: interleaveDrafts places each draft after the nearest held entry before it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L215 ]
[test: two peers moving scenarios concurrently converge on one order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L224 ]
[test: the legacy numberless file is a projection of a rank-less document, so it is not drift : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L240 ]
[test: mergeOrder lets the side that moved win, ours when both did, and keeps the other side's additions next to where it put them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L251 ]
[test: threeWayFeature keeps a reorder made on one side : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L260 ]
[test: a save in a new order writes the file renumbered, and the editor reads it back in that order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L282 ]
[test: the sync tick leaves a file from before the numbers alone until it is saved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrder.test.ts#L313 ]
[test: withScenario keeps the order, replacing in place, inserting at insertAt, else appending : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L26 ]
[test: withScenarioMoved moves one scenario and leaves the rest in order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L34 ]
[test: scenarioNumbers counts the scenarios the file holds and skips drafts : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L43 ]
[test: a new scenario is appended (or placed at insertAt) and its card is found there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specEditorPane.test.tsx#L34 ]
[test: newScenarioDraft is a new draft under the cleaned name, at insertAt when given : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L55 ]
[test: insertAfterScenario lands right after the pane's scenario, wherever its save left it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L64 ]

## S9: Recent folder list @v1 [published]

**Created by:** vydra

**Updated by:** vydra

There is a small down arrow icon next to folder name that brings up a list of previous folders. Support up to 10 folders.

## S10: Spec will be added under the folder that is highlighted @v1 [published]

**Created by:** vydra

**Updated by:** vydra

When adding a spec (scenario), it must be added under the highlighted (focused) folder.

## S11: User-entered text is cleaned up @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

Whatever the user types is saved without the whitespace they did not mean —
a pasted title's trailing blank, a double space, the empty lines around a
message — in every field, dialog and prompt, and by the server too, so an
agent or plugin calling the API gets the same.

- When: the user saves a one-line value — a feature, folder, scenario, page,
  issue, test plan, case or run name, a title, a session name, a tool name,
  a test-run note
- Then: it is saved trimmed, with every inner run of spaces, tabs or line
  breaks collapsed to one space: `"  Quote   Policy "` is saved as
  `Quote Policy`
- When: the user saves multi-line text — an issue body or comment, a test
  case body, a plan description, a message to the coding agent
- Then: the blank lines before and after it and the trailing spaces are
  dropped, but its indentation and everything inside it stay as typed; text
  that turns out to be one line is trimmed whole
- Paths and urls — a data directory, a plugin folder, a marketplace or ticket
  url — are only trimmed: a folder name may hold a double space.
- Whitespace alone counts as empty: a required field refuses it, an optional
  one is left blank.
- A published scenario keeps its heading exactly as published, since it is
  immutable; names are still compared cleaned, so it is found under either
  spelling.
- Whole documents — the README, a page, a scenario's body — are saved as
  written (a scenario body's surrounding blank lines already go when the
  feature file is parsed), and a Markdown field being autosaved never loses
  the newline just typed under the caret.

[test: loses the whitespace around it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/text.test.ts#L7 ]
[test: keeps one space for every inner run : https://github.com/SpecDriven/specdriven-app/blob/main/tests/text.test.ts#L12 ]
[test: keeps the first line's indentation and everything inside : https://github.com/SpecDriven/specdriven-app/blob/main/tests/text.test.ts#L31 ]
[test: that is one line after all is trimmed whole : https://github.com/SpecDriven/specdriven-app/blob/main/tests/text.test.ts#L40 ]
[test: a feature's typed name is saved cleaned : https://github.com/SpecDriven/specdriven-app/blob/main/tests/features.test.ts#L132 ]
[test: a published scenario keeps its heading verbatim : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioRenameLoop.test.ts#L130 ]
[test: a plugin folder and a trusted folder are saved trimmed, inner spaces kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsWhitespace.test.ts#L53 ]

## S12: Specs section head counts the project's scenarios by status @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

The `Features` section head in the left pane carries a small rollup of how
many scenarios the project has in each status, so the balance of draft,
proposed, published and implemented work is visible at a glance without opening a feature.

- Given: a project whose features hold scenarios in a mix of draft, proposed
  and published states
- Then: the `Features` head shows three counts — draft, proposed, published —
  each beside its status glyph, in that order, reusing the same glyph
  vocabulary as the filter menu and the status chips (the Design system's one
  status-icon set).
- The counts are the project totals across every feature, and do not change
  when a Status, Assignee or attribute filter narrows the tree below.
- A status with no scenarios still shows its `0`, so the three always read
  together.
- A fourth count, implemented, joins them once the project has an implemented
  scenario; those are not in the published count.
- In a sidebar too narrow for the counts, the Filter chip and the head's
  action icons on one line, the chip and the icons go to a second line.
- A project with no scenarios at all shows no rollup rather than three zeroes.
- The rollup names itself for a screen reader as `<n> draft, <n> proposed,
  <n> published`, with `<n> implemented` after it when there are any; the
  glyphs themselves are decorative.

[test: shows each status count with a glyph and names the triplet : https://github.com/SpecDriven/specdriven-app/blob/main/tests/statusCounts.test.tsx#L11 ]
[test: renders nothing when there are no scenarios : https://github.com/SpecDriven/specdriven-app/blob/main/tests/statusCounts.test.tsx#L26 ]
[test: an implemented count joins once there is one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/statusCounts.test.tsx#L30 ]
[test: counts zero in a status without hiding the others : https://github.com/SpecDriven/specdriven-app/blob/main/tests/statusCounts.test.tsx#L37 ]

## S13: A push that fails is shown @v1 [proposed]

- Given: the app cannot push to the data repo's remote — the built-in
  engine with no GitHub sign-in, or no network
- When: a sync commits an edit and its push fails
- Then: the edit stays committed on this computer
- and the Sync button shows a warning whose tooltip gives the reason
- and a toast gives the reason once, not on every sync, with a way into
  Settings when the reason is a missing sign-in
- and the editors' autosave hints say the edit is saved on this computer
  only, instead of "the next sync pushes it"
- and all three go back to normal once a push goes through

A failed push used to reach the log and nothing else, so the page kept
promising a push that was not happening (git-operations.md).

[test: a tick whose push fails keeps the commit and tells the page why : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pushFailure.test.ts#L76 ]
[test: while a push fails the Sync button, a toast and the autosave hint say so, and all clear once it goes through : https://github.com/SpecDriven/specdriven-app/blob/main/tests/syncProblem.test.tsx#L137 ]
[test: the listing carries the push problem to the page, and null when there is none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/syncProblem.test.tsx#L182 ]
[test: an autosave hint promises a push only while pushes go through : https://github.com/SpecDriven/specdriven-app/blob/main/tests/syncProblem.test.tsx#L196 ]

## S14: Commits a failed push left behind are pushed by the next sync @v1 [proposed]

- Given: earlier syncs committed edits they could not push
- and nothing has been edited since
- When: a sync runs that can reach the remote — the user signed in, or
  the network is back
- Then: the waiting commits are pushed, without waiting for the next edit

[test: commits a failed push left behind go up on the next tick that can push, with nothing new to save : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pushFailure.test.ts#L97 ]

## S15: A git command that hangs is stopped @v1 [proposed]

- Given: the data repo's remote stops answering in the middle of a pull,
  push, fetch or clone
- When: the command has reported no progress for 50 seconds
- Then: the command is stopped
- and the sync reports it the way it reports any failed pull or push,
  naming the command and its limit
- and a sync started with the Sync button reports that, rather than losing
  its connection to the app first
- and the remote is waited for once: the pushes of that sync, and a sync
  asked for while it waited, do not wait out the limit again
- and edits saved meanwhile are committed at once, and pushed by the first
  sync the remote answers
- and a command that keeps reporting progress is not stopped for being
  slow — a large file on a slow connection finishes — until it has run 30
  minutes in all
- and when it is the GitHub CLI that does not answer, git goes on with
  github.com alone, and the CLI is asked again until it answers

A remote that never answered used to hold the sync, and every save behind
it, for as long as the connection stayed open (git-operations.md). The
limit is on silence, not on length: git is asked to report its progress, so
a transfer that is slow is told from one that hangs. The built-in engine
runs inside the app and cannot be stopped in the middle of a command, so it
has no time limit.

[test: a pull that hangs is stopped, and an edit saved meanwhile is committed at once and pushed when the remote answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/hungGit.test.ts#L83 ]
[test: a remote that answers nothing is waited for once, by the sync that found it and by the one asked for meanwhile : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/hungGit.test.ts#L115 ]
[test: a pull that keeps reporting progress is left to finish, however long it has run : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/hungGit.test.ts#L152 ]
[test: a command past its time limit is stopped and answers with exit code 124 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L48 ]
[test: a command that ignores SIGTERM is killed after the grace period : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L61 ]
[test: an interrupted run stops its process before the interruption completes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L71 ]
[test: a command that finishes within its limit answers as it would without one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L88 ]
[test: without a limit, input reaches stdin and a missing command answers with exit code 1 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L93 ]
[test: a command that keeps writing runs past its quiet limit : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L105 ]
[test: a command that has gone quiet for its limit is stopped and says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L115 ]
[test: a limit is worded in the unit a person would use : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/commands.test.ts#L132 ]
[test: the commands that move data are limited by their silence, the ones that only ask by their length : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/gitLimits.test.ts#L44 ]
[test: the progress a command reported is not part of what it says when it fails : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/gitLimits.test.ts#L53 ]
[test: a gh that was too slow to answer is asked again until it answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/gitLimits.test.ts#L81 ]

## S16: Git operations on one folder run one at a time @v1 [proposed]

- When: two saves, or a save and a sync, work on the same data folder at
  the same moment
- Then: what changes the folder's files — a commit, a merge, a move —
  runs one after the other
- and what talks to the remote — a fetch, a push — runs one after the
  other
- and a commit does not wait for the remote: an edit is committed while a
  pull is still waiting on the network
- and every one of them is committed and pushed
- and operations on different folders do not wait for each other

Saves that committed at the same moment used to race each other for the
index, and one of them failed. On the built-in engine, which runs inside
the app, everything on one folder takes turns.

[test: saves committing at once on one folder all reach the remote : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/repoLock.test.ts#L28 ]
[test: a folder's lock does not hold up another folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/repoLock.test.ts#L44 ]
[test: a folder's local work does not wait for its remote work, and remote work takes turns : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/repoLock.test.ts#L91 ]

## S17: Sync ticks never overlap @v1 [proposed]

- When: a sync is asked for while one is running on the same folder — by
  the reload timer, the Sync button, or the app starting
- Then: it waits for the running one to finish, then runs
- and syncs asked for while one is already waiting are served by that one
- and a sync that takes longer than the reload interval is not started
  again beside itself
- and a reload frequency changed during a sync takes effect after it,
  without cutting it short
- and a save waits only for the git command running, not for the whole
  sync

[test: syncs asked for while one waits are served by one tick : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/hungGit.test.ts#L135 ]
[test: ticks asked for at once on one folder take turns and both go through : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/hungGit.test.ts#L169 ]
[test: ticks on one folder take turns; a save is not held up by a tick : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sync/repoLock.test.ts#L68 ]
[test: a task slower than the interval is never entered twice : https://github.com/SpecDriven/specdriven-app/blob/main/tests/reload.test.ts#L109 ]
[test: a new frequency set while the task runs does not start a second one beside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/reload.test.ts#L120 ]
[test: a task that throws does not end the schedule : https://github.com/SpecDriven/specdriven-app/blob/main/tests/reload.test.ts#L135 ]

## S18: Quitting the app ends its work in order @v1 [proposed]

- When: the app is quit — the desktop app is closed, or the web server is
  stopped with Ctrl-C or a signal from outside
- Then: no new sync begins, and the web server takes no new request
- and a sync or a save in the middle of its git work gets two seconds to
  finish it
- and a git command still running after that is stopped, and nothing is
  started in its place
- and the coding agent sessions are ended and their records saved before
  the app is gone
- and the app is gone within about four seconds, whatever was running
- and the web server exits with the signal's usual code: 130 after Ctrl-C,
  143 after a stop

The web server used to end on the spot, in the middle of whatever it was
doing, and a git command waiting on a remote that never answered was left
running after it. The desktop app ended its agent sessions without waiting
for their records to be saved. What a shutdown cuts short is picked up by
the next start: commits that were not pushed go up with its first sync.

[test: SIGTERM ends the web server in order, which stops listening and exits with 143 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L498 ]
[test: a git command that hangs does not hold the shutdown up and does not outlive the server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L513 ]
[test: closing the locks waits for the git work that runs, then turns new work away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L80 ]
[test: a sync that runs while the locks close still gets its git work done; the next one is turned away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L108 ]
[test: git work that outlasts the wait is not waited for, and what it would do next does not begin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L142 ]
[test: git work asked of the app after its locks closed is refused as shutting down : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L212 ]
[test: disposing the runtime interrupts what still waits on it, and nothing runs on it afterwards : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L229 ]
[test: a command still running at shutdown is stopped, and its run answers as a failed command : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L248 ]
[test: stages run one after another, the steps of a stage side by side : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L261 ]
[test: a step that fails or does not answer within its limit is reported, and the shutdown goes on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L292 ]
[test: src/server/shutdown.ts loads first without a cycle through what it stops : https://github.com/SpecDriven/specdriven-app/blob/main/tests/importCycles.test.ts#L54 ]
[test: the app's own shutdown stops the reload timer and a running command, and leaves nothing to run on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L316 ]
[test: stopping the background work stops the reload timer, and may be asked for twice : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L368 ]
[test: the shutdown's limits add up to less than the five seconds a hosted gateway waits before it kills a worker : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L377 ]
[test: signal handlers asked for again by a hot reload are installed once and act for the reloaded code : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shutdown.test.ts#L396 ]

## S19: A spec folder that cannot be pushed to opens read only @v1 [proposed]

- Given: a spec folder whose remote does not let this account push —
  write access not granted, or no sign-in
- When: the folder is opened
- Then: the app asks the remote with a dry-run push, which sends nothing
- and a dialog says the folder is read only, why — in the remote's own
  words, without the ssh host key drawing — and what to do: ask for write
  access or sign in, then Check again
- and a "Read only" line under the folder name opens the dialog again
- and the specs lock as on the public specs site: no create, edit, move or
  delete, scenarios and the README shown as pages, the plugin tabs' pages
  too
- and Settings, the folder switch and Sync's pulls stay as they were
- and the failing push is not also shown as a toast or a struck-through
  Sync icon
- and a remote that does not answer — offline, too slow — leaves the
  folder editable; a folder that is not a git repository of its own, or
  whose repository has no remote, stays editable too, kept on this
  computer only
- and Check again, or a later sync, unlocks the folder once write access
  is granted
- and a remote added later to a folder kept on this computer only — `git
  remote add origin <url>` — gets everything saved meanwhile on the next
  sync, and the branch tracks it from then on

Issue #467: a spec repo without write access used to open as if it could be
edited; every edit was saved on this computer only, and the push's error —
ssh host key art included — came up as a toast.

Issue #505: a spec folder with no remote is kept on this computer only, and
stays editable; it used to open read only.

[test: a git repository with no remote stays editable, kept on this computer only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L107 ]
[test: a remote added later gets what was saved while the folder was local, and is tracked from then on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L119 ]
[test: a remote that takes pushes leaves the folder editable and is sent nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L151 ]
[test: a folder that is no git repository of its own stays editable : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L162 ]
[test: a remote that does not answer leaves the folder editable : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L169 ]
[test: a remote that refuses this account's pushes opens the folder read only, in the remote's words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L190 ]
[test: GitHub's refusals over ssh and https are a no, in git's words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L244 ]
[test: a credential problem is a no with the sign-in hint : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L256 ]
[test: a network that is down says nothing about access : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L262 ]
[test: ssh's host key art is taken out of what git said and nothing else is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L271 ]
[test: 200 takes pushes, asked at the receive-pack refs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L295 ]
[test: 401 is a no with the sign-in hint, 403 a no in the host's words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L305 ]
[test: a host that cannot be reached, or a credential in the url, says nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L321 ]
[test: a folder this account cannot push to opens read only with a dialog, and Check again unlocks it once access is granted : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnlyPage.test.tsx#L145 ]
[test: the listing carries why the folder is read only, and null when it is not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnlyPage.test.tsx#L217 ]
[test: an answer stands until Check again asks the remote afresh : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L219 ]
[test: a credential written into the remote url never reaches the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/repoReadOnly.test.ts#L230 ]
[test: a refused push names the remote as people read it and shows what it said : https://github.com/SpecDriven/specdriven-app/blob/main/tests/readOnlyRepoDialog.test.tsx#L93 ]
[test: Check again says when the folder is still read only, and closes once it unlocks : https://github.com/SpecDriven/specdriven-app/blob/main/tests/readOnlyRepoDialog.test.tsx#L113 ]
[test: the remote is shown without its scheme, a credential or .git : https://github.com/SpecDriven/specdriven-app/blob/main/tests/readOnlyRepoDialog.test.tsx#L129 ]
[test: the Read only line says why in one sentence, and a sign-in problem points to Settings : https://github.com/SpecDriven/specdriven-app/blob/main/tests/readOnlyRepoDialog.test.tsx#L136 ]
[test: only a refusal locks the folder; no remote or anything else the server says leaves it editable : https://github.com/SpecDriven/specdriven-app/blob/main/tests/readOnlyRepoDialog.test.tsx#L142 ]

## S20: New version below @v1 [proposed]

- Given: a feature open on its page, with a scenario at any status —
  draft, proposed or published — say `Renewal` at v1
- When: the user picks `New version below` from the scenario card's `⋯`
  menu, right after `New scenario below`
- Then: a copy of the scenario — its body, test links, ticket and other
  links, attributes and polarity — is added right after it as its next
  version: one past the highest version carrying its name, so v1 becomes
  v2, and v2 becomes v3
- and the copy is a draft, saved the moment it opens in the editor pane,
  like a scenario added with `New scenario below`; the user edits it from
  there, and the scenario it was copied from is left as it was
- and the pane shows the copy's version — v2 — from the moment it opens,
  while that first save is still on its way too, never one past it
- and the copy starts with no files of its own: they stay with the
  version they were attached to
- The editor pane's `⋯` offers `New version below` too, after `New
  scenario below`: the pane saves first, and the copy is made of the
  scenario as that save left it.
- `New version below` is unavailable on a card while the editor pane is
  open.

[test: newVersionDraft copies the scenario as its next version, right after it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L76 ]
[test: adds a copy of the scenario as its next version, right after it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioEditorDraft.test.tsx#L192 ]
[test: editorVersion leaves the pane's own entry out while its first save is away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioOrderClient.test.tsx#L101 ]
[test: the pane shows v2, not v3, until the save comes back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/scenarioEditorDraft.test.tsx#L226 ]

## S21: Edits not committed yet do not keep a teammate's changes out @v1 [proposed]

- Given: an edit saved to a page or a feature since the last sync, so it is in the file and not committed yet
- and a teammate has pushed an edit to the same file
- When: a sync runs, or the feature is published
- Then: the saved edit is committed first and the teammate's edit is merged with it, in that same sync
- and the push that follows goes through, with no "Saved changes are not being pushed" warning
- and edits to the same lines are a merge conflict like any other: resolved from the documents where they can be, else shown in the merge conflict dialog
- and a saved edit is left for the sync to commit as before when the teammate changed other files, or nothing
- and a file created here and not committed yet is treated the same way when the teammate pushed a file of that name
- and a remote that cannot be reached is not asked a second time: the edit waits for the sync's own commit
- and a folder the app only reads, such as the plugin marketplace's, is never committed to

Git refuses a merge that has to update a file holding an uncommitted change. The sync's pull used to be refused that way, so nothing came in, and the commit and push that followed were turned down as behind the remote. It happened again on every sync for as long as the file was edited before the next one, and a publish failed outright with "Publish failed — git pull".

[test: a sync merges a teammate's push into a file with an edit not committed yet, and its own push goes through : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L96 ]
[test: a pull that may commit saved edits commits them only when the merge is refused for them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L119 ]
[test: a file not tracked yet that a teammate pushed too is committed and merged : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L147 ]
[test: a remote out of reach is not asked twice, and the edit is left for the sync to commit : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L164 ]
[test: a pull that may not commit is refused over an edit not committed yet, and changes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L177 ]
[test: edits to the same line, one of them not committed yet, become a merge conflict to resolve : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pullOverSaved.test.ts#L191 ]
[test: publish over a concurrent edit merges when this side's last save is not committed yet : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/automergeSync.test.ts#L306 ]
