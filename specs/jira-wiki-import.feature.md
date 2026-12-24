# Import from Jira/Wiki

**Updated by:** David Vydra

A feature can be proposed from what a team already wrote: up to five Jira
issues and up to five Confluence pages, named by their urls. The app reads
them with the personal access tokens this device holds, hands the text to an
agent plugin's one-shot turn — Claude or Codex, whichever is installed, the
user choosing when both are — and shows the proposed title and up to fifteen
scenarios for review. "Create feature" writes the kept ones as proposed
scenarios into a new `.feature.md` in the chosen folder and opens it. When
the sources describe more than fifteen scenarios the dialog says so and asks
before fetching the rest.

Jira and Confluence are each switched on in Settings, off until then: Jira by turning on the Jira plugin under Settings → Plugins (jira-integration/jira-plugin.feature.md "Jira is on while the plugin is on"), Confluence by turning on the Confluence plugin there (external-links/confluence-wiki.feature.md "Confluence is on while the plugin is on"). With
both on the importer reads either kind in one dialog; with only one on it
reads only that kind, and the dialog's heading names it; with neither on
there is no "Import here…" in the folder's ⋯ menu at all.

The import is a plugin of its own, Import specs, installed from the SpecDriven
marketplace (built into the app until 0.1.338) and listed under Settings →
Plugins. It switches itself on in every data folder
once, a folder from before it included, so nobody has to find it; switched
off there it stays off, and its menu item, palette command, dialogs, Settings
section and routes are gone. Jira's and Confluence's readers and tokens stay
with their own plugins.

Jira issues are read by the Jira plugin (jira-integration/jira-plugin.feature.md), which also keeps the Jira tokens. Wiki pages are read by the Confluence plugin, which keeps the wiki tokens. Jira is Server / Data Center (REST API 2), reached with a personal access token kept per site on this device like the Confluence token (external-links/confluence-wiki.feature.md) — never in settings.yaml or the data repo. Nothing is written to Jira or Confluence.

Not in this version: Jira Cloud (it signs in with the user's email and an API token; planned for the Jira plugin), linking the feature or its
scenarios back to the issues as ticket links, and importing the same sources
again into the feature they made.

## S1: The sources: up to five issues and five pages @v1 [proposed]

- Given: a folder's ⋯ menu, with "Import here…" — or "Import…" in the
  command palette, for the folder selected in the tree
- When: the user pastes a Jira issue url — `https://jira.acme.com/browse/ABC-123`,
  the project's issue page, or a board's selected issue — or a Confluence
  page url, and presses Add
- Then: the url joins the list as a Jira or Confluence row, named by the
  issue key or the page, each with Remove
- and Add waits for an issue or page url on a site with a token, and says
  what is missing: not such a url, already in the list, no token for that
  site, or the fifth issue or page already there
- and a Jira issue is read with its rendered description, its other text
  fields (Acceptance Criteria, say) by name, its sub-tasks and comments; a
  Confluence page as its export view — all converted to the markdown the
  editor reads, long ones cut to a readable length

[test: reads /browse/KEY, the project's issue page and a board's selected issue : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L9 ]
[test: keeps a context path and a port in the site's base, and upper-cases the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L23 ]
[test: is null for what names no issue : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L30 ]
[test: is built the way Jira shows it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L41 ]
[test: is a Jira issue, a Confluence page, or nothing : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L42 ]
[test: at most five of each kind, and at least one : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L57 ]
[test: a modal dialog with the url field, Add and Analyze, naming the folder : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L78 ]
[test: a url is a Jira issue or a Confluence page row : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L170 ]
[test: Add waits for an issue or page url on a site with a token, within the limits : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L185 ]
[test: refuses more than five of a kind, an unknown url, and a site without a token : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L173 ]
[test: the sites an import can read from are the readers' : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L353 ]
[test: reads the issues and the page as markdown into one turn, and answers the proposal : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L199 ]

## S2: The agent that reads them @v1 [proposed]

- Given: the import dialog
- When: an agent plugin that answers one-shot turns is installed and its CLI
  is on PATH
- Then: with one such agent the dialog names it ("Analyzed by Claude"); with
  two or more, an "Analyze with" choice offers them, the last choice kept
  for next time; with none, Analyze is off and the dialog says to install
  the Claude or Codex agent plugin
- and the turn is one no-tools turn held to a JSON answer — a title, at most
  fifteen scenarios, and the names of the rest — with no session record and
  nothing to ask permission for
- and the Codex plugin answers such turns through `codex exec`, read-only
  and ephemeral, the answer's shape given as a schema

[test: the agent is named with one, chosen with two, missed with none : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L91 ]
[test: the agents offered are the available ones that answer one-shot turns : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L165 ]
[test: needs an agent that answers one-shot turns : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L190 ]
[test: asks the chosen agent, and passes the names already shown : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L231 ]
[test: is held to a title, at most fifteen scenarios and the names of the rest : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L82 ]
[test: the provider advertises one-shot turns and answers them through codex exec : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/oneShot.test.ts#L101 ]
[test: runs `codex exec` read-only, ephemeral, on the work dir, with the schema and out file; the prompt on stdin : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/oneShot.test.ts#L106 ]
[test: a non-zero exit is an error carrying the stderr tail : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/oneShot.test.ts#L164 ]
[test: a child that never answers is killed when the time is up : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/oneShot.test.ts#L198 ]

## S3: A proposed title and scenarios, reviewed before the feature is written @v1 [proposed]

- Given: the sources are listed and an agent can read them
- When: the user presses Analyze
- Then: the agent proposes a feature title and up to fifteen scenarios, each
  a name and a body of Given/When/Then bullets, each naming the issue or
  page it rests on
- and the dialog shows them for review: the title to edit, each scenario
  with a checkbox to keep it, its name to edit and its body to show; Back
  returns to the sources
- and "Create feature" writes the kept scenarios as `## S<n>: <name> @v1
  [proposed]`, numbered in the agent's order of importance, into a new
  feature file in the folder, named after the title, a first line
  naming the sources — `_Imported from Jira [ABC-123](url) and Confluence
  [Page](url)._` — and each scenario's sources on its last line; the file is
  committed and opened, and the toast says what was imported
- and a name loses what the heading syntax would misread, repeats are told
  apart, and no body line reads as a heading, a test link or a ticket link
- and the Jira issues it was read from are the feature's tickets, one
  `[Jira:ABC-123](url)` line each above the sources line, at most five
  (external-links/project-management-jira-linear-etc.feature.md "Several
  tickets on a feature"); a Confluence-only import links none

[test: shows each source with its url and text, and what has been proposed already : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L72 ]
[test: a structured answer, or JSON in the words, is a proposal; anything else is none : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L89 ]
[test: loses what the heading syntax would misread, and is one line : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L124 ]
[test: the Jira issues as tickets, the sources under the title, each scenario proposed and numbered in the agent's order, with its body and where it came from : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L139 ]
[test: a key read from the url when the title is not one; repeats dropped; no more than five : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L210 ]
[test: a wiki-only import links no ticket : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L227 ]
[test: names are cleaned and repeats told apart; a body keeps nothing the parser would lift out : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L188 ]
[test: the title, each scenario kept or dropped with its body on show, and Create with the count : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L256 ]
[test: Create waits for a title and a kept scenario : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L278 ]
[test: writes the kept scenarios as proposed into the folder, naming the sources : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L455 ]

## S4: More than fifteen is asked about before continuing @v1 [proposed]

- Given: the sources describe more scenarios than one answer holds
- When: the agent answers with fifteen and names the rest
- Then: the review step says how many more the sources describe, and which,
  with Continue
- and Continue asks the agent again, telling it which scenarios have been
  proposed already, and appends the next batch — until nothing is left
- and an answer with more than fifteen scenarios in it is cut to fifteen

[test: more than fifteen is said, with Continue; nothing when the sources hold no more : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L271 ]
[test: more than fifteen scenarios in one answer are cut to fifteen : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L116 ]
[test: asks the chosen agent, and passes the names already shown : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L231 ]

## S5: What cannot be imported says why @v1 [proposed]

- Given: the import dialog
- When: a site has no token, Jira or Confluence refuses the token, an issue
  or page is not there, no agent can answer, the agent's turn fails or
  answers with something else, or a feature file of that name is already in
  the folder
- Then: the dialog shows one sentence saying which — the url that failed,
  the agent that could not, the file already there by its name — and
  nothing is written

[test: what Jira or Confluence refuses says which url : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L316 ]
[test: a text-only JSON answer parses too; a failed turn or an odd answer says who could not : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L298 ]
[test: a feature already there is reported, not replaced; a title or scenarios are needed : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L465 ]

## S6: Off in the demo and the hosted app @v1 [proposed]

- Given: the demo, or the hosted app
- When: the user opens a folder's ⋯ menu or Settings
- Then: there is no "Import here…" and no Import specs section, and
  the server refuses the Jira and import routes — the demo has no token and
  no agent, the hosted app keeps no device secrets

[test: the hosted app refuses the import altogether : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L479 ]
[test: demo mode refuses the import : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L492 ]
[test: none of it in the demo or the hosted app : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L100 ]

## S7: The model the agent answers with @v1 [proposed]

- Given: the import dialog, with an agent that can read the sources
- When: the user looks under the agent
- Then: a Model field, a dropdown of the models that agent offers — what
  its sign-in lists (the account's models, a proxy's `GET /v1/models`, its
  CLI's aliases), narrowed to the names the agent's own Settings section
  lists for it (Settings → Claude's "Claude models") — holds the agent's own
  default (Settings → Claude's), else the first; Analyze asks the agent with
  the model the field shows, and choosing another agent fills in that
  agent's; an agent that offers no models gets its Settings list
  alone, and with none listed either the field offers none and the agent
  answers with its own default
- and a model name that is not one (spaces, a leading dash) is said under
  the field and refused by the server; the Claude plugin passes the model to
  Claude Code, the Codex plugin to `codex exec -m`

[test: a Model field of the models the agent offers, its default chosen : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L103 ]
[test: a model name is a CLI's name for one; anything else is said : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L156 ]
[test: the model asked for reaches the agent; none leaves the agent's own; an odd name is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L285 ]
[test: a model asked for is the query's model : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/oneShot.test.ts#L64 ]
[test: no model asked for and none in Settings leaves Claude Code's own default : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/oneShot.test.ts#L83 ]
[test: no model asked for and none in Settings is the first the data repo lists for Claude : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/oneShot.test.ts#L89 ]
[test: a model asked for goes to codex exec as -m; none asked for leaves Codex's own default : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/oneShot.test.ts#L144 ]

## S8: Jira and Confluence imports are on while their plugins are @v1 [proposed]

- Given: the Jira plugin and the Confluence plugin under Settings → Plugins (jira-integration/jira-plugin.feature.md "Jira is on while the plugin is on", external-links/confluence-wiki.feature.md "Confluence is on while the plugin is on"), each off on a fresh device
- When: the user turns one on or off
- Then: the folder's ⋯ menu shows "Import here…" only while a switch is on,
  and the palette "Import…" likewise; the dialog's heading says "Jira/Wiki"
  with both, "Jira" with only Jira, "Confluence" with only Confluence
- and the one-kind dialog takes only that kind's urls — a Jira-only import
  refuses a Confluence page url, and the other way round — and the propose
  and create routes refuse the kind whose switch is off, so a stale combined
  request made while a switch was on is refused once it is off
- and the tokens a site already has are kept while its switch is off, ready
  for when it is turned back on

[test: off by default, a fresh device refuses both sides : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L364 ]
[test: a jira-only import rejects a Confluence url with 400 before any read : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L419 ]
[test: a wiki-only import rejects a Jira url with 400 before any read : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L428 ]
[test: a jira-only import proposes from Jira urls : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L437 ]
[test: nothing is offered while no plugin reads a source and Aha! is off : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L68 ]
[test: a settings change is followed; Aha! switched on adds its item, the readers gone take Import away : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L90 ]
[test: the dialog's mode follows the kinds the plugins read : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L131 ]
[test: both on shows the combined heading, field and placeholder (the default) : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L206 ]
[test: Jira only shows the Jira heading and field, and a Confluence url is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L214 ]
[test: Confluence only shows the Confluence heading and field, and a Jira url is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L230 ]
[test: a start with Jira on from when it was built in installs it, mounts it and reads Jira for the import again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L436 ]
[test: Jira off refuses a Jira url and a combined set; Confluence still works : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L378 ]
[test: Confluence off refuses a page url and a combined set; Jira still works : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L388 ]
[test: create refuses the off side : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L398 ]
[test: a start with Confluence on from when it was built in installs it, mounts it and reads wiki pages for the import again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L455 ]

## S9: The import is a plugin that switches itself on @v1 [proposed]

- Given: the Import specs plugin, installed from the marketplace
- When: a data folder opens — a new one, or one whose plugin list was made
  before the plugin existed
- Then: the plugin is switched on in that folder, once, and the folder
  remembers it was
- and switched off under Settings → Plugins it stays off in that folder,
  after a restart too
- and while it is off there is no "Import here…" or "Import from Aha!
  here…" in the folder's ⋯ menu, no "Import…" or "Import from Aha!…" in the
  palette, no Settings → Import specs, and the server answers none of the
  import's routes
- and the palette's import commands are offered only while the Specs tab is
  on, which shows the dialogs

[test: switched off, none of its routes is there : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L512 ]
[test: a folder whose list is from before an installed self-enabling plugin gets it on, and a later switch-off holds : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L253 ]
[test: Import here… is offered while a plugin reads Jira issues or Confluence pages, and opens on the folder : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L74 ]
[test: unmounted, its items, commands and section go, and what it knew is forgotten : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L111 ]
[test: the palette offers them only while the Specs tab, which draws the dialogs, is on : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L123 ]
[test: each data folder keeps its own plugins, and a new one shows Specs alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L117 ]

## S10: An app that had the import built in installs it from the marketplace @v1 [proposed]

- Given: the import was on in a data folder while it was built in, and the app no longer has it built in (after 0.1.338)
- When: the app starts and finds Import specs is not installed
- Then: it installs Import specs from the SpecDriven marketplace, as Settings → Plugins would, and the import is on where it was
- and the Aha! switch and the Aha! keys are the ones it had
- and it does so once: Import specs removed from Settings → Plugins stays removed
- and where the import was switched off in every folder, or was never there, nothing is installed: Import specs is there to install from the marketplace in Settings → Plugins
- and a start that cannot reach the marketplace installs nothing, says so in the log, and tries again next start
- and neither the hosted app nor the demo installs it

[test: Import specs is installed where a folder's list names it, not where it was switched off or never was : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L200 ]
[test: a marketplace that cannot be reached, or a failed install, means another try next start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L122 ]
[test: the switch from before the plugin is taken over once, and a later switch-off holds : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/ahaImport.test.ts#L225 ]
