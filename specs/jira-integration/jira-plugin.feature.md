# Jira Plugin

**Created by:** David Vydra

**Updated by:** David Vydra

Jira is a plugin named `jira`, kept in https://github.com/SpecDriven/plugins and installed from the SpecDriven marketplace. It was built into the app up to 0.1.324; an app that had Jira on installs the plugin by itself. It holds Settings → Jira, reads Jira issues for the app's Import from Jira/Wiki (jira-wiki-import.feature.md), which stays in the app, and adds the Jira tab (jira-pane.feature.md).

From 2.0.0 the plugin reaches Jira only through a Jira MCP server, signed in to at the browser. It no longer calls Jira's own REST API: there is no personal access token form, no pause between calls, and no route for either. A token file saved by an earlier version is left on the device untouched and is not read.

The import writes nothing to Jira. The plugin's Jira tab (jira-pane.feature.md) writes worklogs and the changes to an issue its chat proposed, each only when the user presses the button that says so, and nothing else.

## S1: A Jira site can be read through an MCP server @v1 [proposed]

**Created by:** David Vydra

**Updated by:** David Vydra

- Given: Settings → Jira, with a field for the Jira site's url and a field for its MCP server's url
- When: the user fills in both and presses "Connect"
- Then: the plugin connects to the server over streamable HTTP, and a server that answers is kept with the site
- and a server that asks for no sign-in is connected at once, and one that asks for one opens the sign-in page
- and a blank site, or a server url that is not an http(s) url, is refused before anything is asked
- and a url nothing answers at as an MCP server is not kept, and the form says why
- and a second server for a site takes the place of the first, and Remove forgets the site
- and which site is read through which server is kept in the plugin's settings: it is no secret

[test: a server that asks for no sign-in is kept as soon as it answers, with the tool that reads an issue : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L289 ]
[test: a blank site, or a server url that is none, is refused before anything is asked : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L309 ]
[test: a url nothing answers at as an MCP server is not kept, and says why : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L317 ]
[test: a second server for a site takes the place of the first, and Remove forgets the site : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L328 ]
[test: the server's url is kept without a fragment or a name before the host : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L341 ]
[test: the section offers a site's url and its MCP server's : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L89 ]
[test: it holds the sites reached through an MCP server, and no token or pause : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L59 ]
[test: lists each site with its server and where its sign-in stands, each with Sign in or Check, and Remove : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L99 ]
[test: the list is read from the plugin, empty when it cannot be : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L141 ]
[test: adding, signing in, choosing a tool and removing each go to the plugin, and what it refuses is said : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L151 ]

## S2: A site can be named by any of its issue urls @v1 [proposed]

- Given: Settings → Jira
- When: the user pastes an issue's url instead of the site's url
- Then: the MCP server is kept for the site that issue is on
- and a site under a path, like https://acme.com/jira, keeps the path
- and two urls that differ only in upper and lower case are the same site

[test: a bare site url, or any issue url of it, normalized : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L47 ]
[test: two urls are the same site by origin and context path, whatever the case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L54 ]
[test: the site may be named by one of its issue urls, and is kept in the plugin's settings with its server : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L300 ]

## S3: An MCP server is signed in to at the browser @v1 [proposed]

- Given: a site whose MCP server asks for a sign-in
- When: the user presses "Connect", or "Sign in" on the site's row
- Then: the plugin finds the server's authorization server, registers itself as a client, and Settings opens the sign-in page in the browser
- and the browser comes back to the app: to the plugin's own route on the web server, or in the desktop app to a port of this device the plugin listens on until the browser is back
- and what the browser brings back is checked against the sign-in that is waiting
- and while a sign-in waits, the site's row says so and offers the page again
- and a sign-in refused at the browser is said on its page and under the site, which stays signed out
- and a server that only takes clients registered by hand is not kept, and the form says why
- and a sign-in page that is no web address is never opened
- and "Check" on a signed-in site asks the server again and opens no page

[test: a server that asks for a sign-in answers with the page to open, and the site waits for the browser : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L349 ]
[test: the browser comes back to the app's own route, and the site is signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L366 ]
[test: the desktop app has no address to come back to, so the plugin listens on this device until the browser is back : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L378 ]
[test: what the browser brings back is checked against the sign-in that is waiting : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L392 ]
[test: a sign-in refused at the browser is said on its page and under the site, which stays signed out : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L407 ]
[test: a server whose sign-in the plugin cannot register for is not kept, and says why : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L422 ]
[test: a sign-in page that is no web address is never handed to the browser : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L430 ]
[test: Sign in on a site that is signed in asks the server again and opens no page; on one that is not, it starts over : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L451 ]
[test: a sign-in page that is no web address is given no link : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L118 ]

## S4: What signs in to an MCP server stays on this device @v1 [proposed]

- Given: a site signed in to through its MCP server
- When: the plugin keeps the registered client and the tokens
- Then: they are kept on this device only: in a file only the user can read, or encrypted by the OS in the desktop app
- and they are never written to settings.yaml or the data repo, and never sent to the browser
- and a token that has run out is renewed without the browser; when that fails, the plugin says to sign in again and opens nothing
- and Remove forgets the sign-in, unless another site is read through the same server
- and the sign-in is kept while the plugin is off

[test: the tokens are in an owner-only file of the plugin's, and never in the settings or what the browser half is sent : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L473 ]
[test: Remove forgets the sign-in, unless another site is read through the same server : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L487 ]
[test: the sign-in is kept while the plugin is off : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L499 ]
[test: a token the server no longer takes is renewed without the browser : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L566 ]
[test: a sign-in that can no longer be renewed says to sign in again, and opens nothing : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L580 ]

## S5: Jira is on while the plugin is on @v1 [proposed]

- Given: the Jira plugin, installed from the marketplace in Settings → Plugins
- When: the user turns the plugin on
- Then: Settings → Jira and the Jira tab appear, and the folder's ⋯ menu offers the Jira import
- and turning it off removes them, and the plugin's routes answer "not found"
- and the sites, their sign-ins and the conversation are kept while the plugin is off; the model the chat asks is kept by the app's AI service
- and the plugin has no route for a Jira token or a pause between calls

[test: the browser half goes by the id package.json names : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L33 ]
[test: there while the plugin is on, after qTest and before Confluence, and gone with it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L38 ]
[test: the plugin has no route for a Jira token or a pause between calls : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L627 ]
[test: the routes are gone with the plugin : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L348 ]
[test: there while the plugin is on, at /jira, and gone with it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L65 ]

## S6: An issue is read through the site's MCP server @v1 [proposed]

- Given: the plugin is on and a site has an MCP server that is signed in to
- When: Import from Jira/Wiki is given an issue's url on that site
- Then: the app asks the plugin for the issue, and the plugin calls the server's tool that reads an issue
- and the plugin answers with the issue's key, url and text: markdown or plain text as the tool gave it; JSON as an outline, without what is empty or only for a program, with people, statuses and types by name, and the summary and description ahead of the comments
- and an issue the tool refuses is said with the server's words, and a missing one as not found
- and a site added but never signed in to says to sign in
- and a site with no MCP server says to add one under Settings → Jira
- and with the plugin off the import takes Confluence pages only, and answers a Jira url with "Jira is off; turn on the Jira plugin in Settings → Plugins."

[test: the site is one the import reads, and its issue is the tool's answer as an outline : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L520 ]
[test: an answer in words is read as it is, and one with structured content as that : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L551 ]
[test: a site added but never signed in to says to sign in : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L593 ]
[test: an issue the tool refuses is said with the server's words, a missing one as not found : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L600 ]
[test: a site with no MCP server says to add one, and the import's reader is gone with the plugin and in the demo : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L611 ]
[test: Jira's own JSON loses what is for a program, says who and what by name, and puts the description before the comments : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L705 ]
[test: a name with a text beside it keeps both, and text that only looks like JSON stays as it is : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L768 ]

## S7: The tool that reads an issue can be chosen @v1 [proposed]

- Given: a site's MCP server, asked for its tools
- When: the plugin reads an issue
- Then: the tool is the one found among the server's tools by its name — `jira_get_issue`, `getJiraIssue`, `get_issue` and the like — called with the issue's key under the argument its schema names
- and a server with no tool named so says so and lists its tools, and the site's row in Settings offers them
- and the tool chosen there is the one used, and blank goes back to the one found by its name
- and a chosen tool the server no longer has, or one that takes no issue key, is said

[test: it is found by its name, whatever the server's way of spelling it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L635 ]
[test: the one chosen in Settings is the one used, and one the server no longer has is none : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L644 ]
[test: it is called with the issue's key under the argument its schema names for it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L649 ]
[test: a server with no tool named for it says so with its tools, until one is chosen in Settings : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L669 ]
[test: a tool chosen that the server no longer has, or that takes no issue key, is said : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L691 ]
[test: the tool that reads an issue is the one found by its name until another is chosen, and a server with none says so : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L124 ]

## S8: Not in the demo or the hosted app @v1 [proposed]

- Given: the demo, or the hosted app
- When: the user opens Settings or a folder's ⋯ menu
- Then: there is no Jira section and no Jira import, and the plugin's routes refuse

[test: the hosted app refuses the routes : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L508 ]
[test: not in the demo or the hosted app : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L48 ]

## S9: An app that had Jira on installs it from the marketplace @v1 [proposed]

- Given: Jira was on — in a folder's plugins, or by the switch Settings → Jira had before plugins — and the app no longer has Jira built in (after 0.1.324)
- When: the app starts and finds Jira is not installed
- Then: it installs Jira from the SpecDriven marketplace, as Settings → Plugins would, and Jira is on where it was
- and a site read with a token before then needs its MCP server added under Settings → Jira before it is read again
- and it does so once: a Jira removed from Settings → Plugins stays removed
- and a start that cannot reach the marketplace, or finds no Jira in it, installs nothing, says so in the log, and tries again next start
- and an app that never had Jira on installs nothing: Jira is there to install from the marketplace in Settings → Plugins
- and neither the hosted app nor the demo installs anything this way

[test: Jira on from when it was built in — by its old switch, or on a folder's list — installs it, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L147 ]
[test: an app that never had Jira on installs nothing, and lists no Jira plugin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L495 ]
