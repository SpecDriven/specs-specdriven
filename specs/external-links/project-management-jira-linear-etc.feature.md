# Project Management (Jira, Linear, etc)

**Created by:** vydra

**Updated by:** vydra

## S1: Add link at spec level @v1 [published]

**Created by:** vydra

**Updated by:** vydra

Each spec (scenario) can have its own link.

## S2: Add link to feature @v1 [published]

**Created by:** vydra

**Updated by:** vydra

Add link at feature level

## S3: Publishing links into projected feature (.md) files - Jira @v1 [published]

**Created by:** vydra

**Updated by:** vydra

Given: user settings 'Publish external links' is ON
Write format: [<program short name>:<ticket id>](<web link)
Example: [Jira:ABC-123](https:jira.com/ABC-123)

## S4: Several tickets on a feature @v1 [proposed]

A feature is often tracked under more than one ticket — an epic and its
stories, or one story per release — so the feature carries a list of them;
a scenario carries one per tool.

- Given: project management is switched on in Settings and a feature is open
- When: the user presses the "Ticket" chip in the feature header
- Then: a popover lists the feature's tickets, each a link to the tool with
  a ✕, and an add row — the url, with the tool and ticket id filled in when
  the url gives them away — with an Add button and the count, "2 of 5
  tickets linked"
- and the chip reads "Link ticket" with none, the one ticket's own label
  ("Jira:ABC-123", with the open-in-new-tab icon beside it) with one, and
  the count ("3 tickets") with more
- and a feature links up to 5 tickets: at five the add row gives way to a
  line saying so; a ticket already in the list — the same url, or the same
  id in the same tool, case aside — is refused under the fields
- and each add or remove is saved at once, through the tickets route: the markdown gets one `[Jira:ABC-123](url)` line per
  ticket, together under the heading, while "Publish external links" is on,
  and none while it is off — the document holds them either way
- and a file edited by hand with more than five, or with a repeat, is read
  whole: the repeat is dropped, the rest are kept and shown, each can be
  removed, and the add row waits until there is room
- and a link a plugin has claimed (app/plugins.feature.md "A plugin takes a
  tool's links as its own") is neither listed nor counted here, and stays
  when the tickets change
- and a feature imported from Jira (external-links/jira-wiki-import.feature.md)
  starts with the issues it was read from as its tickets, at most five

[test: a feature carries several tickets, one line each, in order, and writes them back together : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L583 ]
[test: a repeated ticket is dropped on parse, the first kept; a scenario takes one per tool : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L596 ]
[test: reconcile brings the list to the file's, an empty target clears it, a no-op leaves the heads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L612 ]
[test: a three-way merge keeps what either side changed, ticket by ticket : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L628 ]
[test: with the setting off, the editor's view folds every ticket back; drift absorbs a hand-added one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L645 ]
[test: the chip reads the one ticket, or counts them, or offers to link one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L663 ]
[test: a repeat, or a sixth, cannot join the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L670 ]
[test: sets the list — the document holds it, the file one line each, the view has them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L73 ]
[test: refuses a sixth, a repeat, a malformed ticket, a claimed tool's link and a Confluence one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L106 ]
[test: a document from before the list is migrated by the first change : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L118 ]
[test: setting the tickets keeps a claimed tool's links, which are not counted : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L285 ]
[test: a feature with more links than the tickets' limit can still have one removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L297 ]
[test: sets the tickets, answering with the editor's view : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L144 ]
[test: lists the tickets as links with a remove button each, and an add row with the count : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ticketLinkField.test.tsx#L12 ]
[test: at five the add row gives way to the count and how to make room : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ticketLinkField.test.tsx#L35 ]
[test: the Jira issues as tickets, the sources under the title, each scenario proposed and numbered in the agent's order, with its body and where it came from : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L139 ]
[test: with Publish external links off the file stays bare and the view still has them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L88 ]
[test: the description and the rest of the feature survive, since the server's fresh view is what is saved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L97 ]
[test: a malformed body, a non-http url, a sixth and a repeat are 400s with a reason : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L154 ]
[test: with none, only the add row; with the tool set in Settings, the url alone is asked for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ticketLinkField.test.tsx#L25 ]
[test: the server's refusal shows under the fields, and saving disables the buttons : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ticketLinkField.test.tsx#L45 ]

## S5: A pasted url suggests the tool only when it is on the tool's own site @v1 [proposed]

- **Given** the add row of a ticket link, with the tool and ticket id empty
- **When** the user pastes a url on Asana, Trello, Shortcut, Monday or
  Linear — the tool's own domain or a subdomain of it, such as
  `app.asana.com` or `acme.monday.com`
- **Then** the tool's name and the ticket id the url gives away are filled in
- **And** a url on a site whose name only ends in, or contains, the tool's
  domain — `notasana.com`, `monday.com.other.example` — suggests no tool

[test: a tool is suggested for its own domain and subdomains only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/externalLinks.test.ts#L440 ]

## S6: Any tool's link line is a link @v1 [proposed]

- Given: a `.feature.md` with lines of the form `[Tool:ID](url)` at the top
  of a feature or a scenario, whatever the tool
- When: the app reads it
- Then: each is a link of that feature or scenario, in the file's order
- and a feature takes any number; a scenario takes one per tool, and a
  second line of the same tool stays part of its text
- and a line that names a Confluence page is the feature's page, as before
  (confluence-wiki.feature.md)
- and which plugins are on changes who shows a link, never how the file is
  read, so every teammate reads it the same way
- and links are written one to a line, those of one tool together and a
  blank line where the tool changes; a file that has them closer than that
  is not rewritten until something in it is saved
- and when two people change different links of the same feature or scenario
  at the same time — one the ticket, one the test case — both changes stay;
  for the same link changed twice, one of the two stands, the same for
  everyone

[test: are lifted whatever the tool, in the file's order, and round-trip : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L91 ]
[test: of one tool stand together, a blank line where the tool changes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L103 ]
[test: under a scenario are one per tool; a second of the same tool is content : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L113 ]
[test: a file with links of several tools and no blank line between them is not rewritten until something is saved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L207 ]
[test: a ticket and a test case changed at the same time both stay, on a feature and on a scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L155 ]
[test: a scenario given two links of one tool by two peers shows one, the same on both : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L184 ]
[test: keeps a ticket changed on one side and a test case changed on the other : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L216 ]
[test: keeps a removal, and ours when both changed the same link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L223 ]
[test: gives a scenario one link per tool when each side added one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L233 ]

## S7: A link no plugin claims shows among the tickets @v1 [proposed]

- Given: project management is on, and a feature or a scenario has a link of
  a tool whose plugin is off or not installed — a qTest test case, say, in
  the hosted app
- When: the user looks at the feature's tickets, or opens the scenario
- Then: the link is there like a ticket: it opens in a new tab, and ✕ removes
  it
- and under a scenario the "Ticket link" field holds the link of the tool
  Settings names, and the links of other tools are listed below it
- and it counts as a ticket toward the feature's limit
- and once the plugin is on, the link is the plugin's again

[test: a ticket can't go under the plugin's tool, and without the plugin its links are tickets like any other : https://github.com/SpecDriven/specdriven-app/blob/main/tests/linkPrograms.test.tsx#L294 ]
[test: without the plugin the feature's ticket chip shows and removes its link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/linkPrograms.test.tsx#L321 ]
[test: show every link no plugin claims : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L309 ]
[test: a scenario's holds the link of the tool Settings names; the others are left alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/toolLinks.test.ts#L315 ]
