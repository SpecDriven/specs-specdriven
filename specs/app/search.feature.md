# Search

**Created by:** vydra

**Updated by:** vydra

Full-text search over every spec in the data repo, so a growing tree of
feature files stays navigable: any word in a feature description, scenario
name, or scenario body finds its spec in a couple of keystrokes.

## Search field

- A search field sits at the top of the sidebar, directly under the app
  header, with a magnifier icon on its left — the first thing in the
  top-left of the UI, styled with the design-system tokens.
- Placeholder: `Search specs`. While the field has text, a `✕` clear
  button shows inside the field on the right.
- `/` and Cmd/Ctrl+K focus the field from anywhere in the app, except
  while a dialog is open or the user is typing in another field. Cmd/Ctrl+F
  opens the find bar of the editor on the page (editor/common-editor.feature.md
  "Find in the text"), and stays the browser's own Find where there is none.

## Results

- While the query is non-empty, the sidebar's folder tree is replaced by a
  ranked results list; clearing the query (or pressing Escape in the field)
  restores the tree exactly as it was.
- Matching is indexed full-text over feature names, feature descriptions,
  scenario names, and scenario bodies (the `### Tests` table is not
  indexed). Prefix matches and small typos still hit; matches in names
  rank above matches in bodies. Each scenario version is its own result.
- A feature's and a scenario's custom attributes are indexed too
  (app/custom-attributes.feature.md "Search finds attributes"), ranked
  between names and bodies; a hit that only its attributes matched shows
  their line as its snippet.
- A result row shows the feature name — plus `› <scenario name> v<N>` for
  scenario hits — and a short snippet around the first match, with the
  matched words highlighted.
- Results are fetched as the user types (debounced); a stale response
  never overwrites a newer query's results.
- The list serves at most a handful of screens of results (default 20,
  capped at 50) — ranking, not scrolling, is the tool.

## S1: a body match is found with a snippet @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: some scenario body in the data repo contains the word "premium"
  and no scenario or feature name contains it
- When: the user types `premium` into the search field
- Then: the sidebar shows a result row for that scenario — feature name,
  `› <scenario> v<N>` crumb, and a snippet containing "premium"
  highlighted

## S2: clicking a result opens it like its deep link @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a scenario hit for `quotes.feature.md` scenario "Basic quote" v2
- When: the user clicks the result (or moves the highlight with ↑/↓ and
  presses Enter)
- Then: that scenario's page opens, with its card selected underneath, and
  the address bar shows `/features/quotes/scenarios/basic-quote/v2` —
  exactly as if the deep link had been opened (navigation.feature.md). A
  feature hit opens the feature page. The query is kept so other results
  can be visited.
- And: the editor the hit opens marks the words the hit matched on, in its
  source and in its preview alike, and scrolls the first mark into view;
  opened without a search, it carries no marks

[test: the source paints the marks over its text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/searchHighlight.test.tsx#L132 ]
[test: a published scenario's preview marks the rendered text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/searchHighlight.test.tsx#L142 ]
[test: without terms the editor is as it was — no marks : https://github.com/SpecDriven/specdriven-app/blob/main/tests/searchHighlight.test.tsx#L149 ]

## S3: Escape or ✕ restores the tree @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: an active query with results showing
- When: the user presses Escape in the field, or clicks the `✕` button
- Then: the query clears and the sidebar shows the folder tree again

## S4: name matches rank above body matches @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a scenario named "Premium rules" and another scenario that only
  mentions "premium" in its body
- When: the user searches `premium`
- Then: both are listed and the scenario named "Premium rules" ranks first

## S5: no matches @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user searches a word that appears nowhere
- Then: the sidebar shows `No matches for "<query>"` instead of results

## S6: prefix and fuzzy matches hit @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: specs containing the word "premium"
- When: the user searches `prem`, or the typo `premum`
- Then: the "premium" specs are found either way

## S7: search before a data repo is configured @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the settings file has no data repo recorded
- Then: the repo prompt shows first (app-start.feature.md); the search
  field only exists alongside the sidebar tree once a repo is accepted

## S8: the index follows external file changes @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a search for "premium" returns results
- When: a spec file is changed, added, or deleted outside the app (editor,
  `git pull`, the reload cron) and the user searches again
- Then: the results reflect the new content — new text is found, text
  that no longer exists is not
