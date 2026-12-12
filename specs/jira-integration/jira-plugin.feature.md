# Jira Plugin

**Created by:** David Vydra

**Updated by:** David Vydra

Jira is a plugin named `jira`, kept in https://github.com/SpecDriven/plugins. It holds the Jira token form under Settings → Jira and reads Jira issues for the app's Import from Jira/Wiki (jira-wiki-import.feature.md), which stays in the app.

This version signs in to Jira Server / Data Center with a personal access token. Jira Cloud is planned for the same plugin: the calls that read an issue are the same, and what differs is the sign-in (an email and an API token), how a token is checked, and the shape of an issue's url.

Nothing is written to Jira.

## S1: A Jira token is checked before it is kept @v1 [proposed]

**Created by:** David Vydra

**Updated by:** David Vydra

- Given: Settings → Jira, with a field for the site's url and a field for a personal access token
- When: the user fills in both and presses "Save token"
- Then: the app asks Jira who the token signs in as
- and a token Jira accepts is kept, and the site joins the list
- and a token Jira refuses, or one that signs in as nobody, is not kept, and the form says why
- and a blank token, or a url that is not a site, is refused before Jira is asked
- and the form says where to make a token: in Jira, under the profile → Personal Access Tokens

[test: a token Jira accepts is kept, owner-only, and listed without the token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L188 ]
[test: a token Jira refuses, or that names nobody, is not kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L201 ]
[test: a blank token or a url that is no site is refused before Jira is asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L211 ]
[test: offers the url and token fields, the token as a password : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraWikiDialog.test.tsx#L272 ]

## S2: A site can be named by any of its issue urls @v1 [proposed]

- Given: Settings → Jira
- When: the user pastes an issue's url instead of the site's url
- Then: the token is kept for the site that issue is on
- and a site under a path, like https://acme.com/jira, keeps the path
- and two urls that differ only in upper and lower case are the same site

[test: a bare site url, or any issue url of it, normalized : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L47 ]
[test: two urls are the same site by origin and context path, whatever the case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L54 ]

## S3: Saved sites are listed, never their tokens @v1 [proposed]

- Given: Settings → Jira, with a token saved for one or more sites
- When: the user looks at the list
- Then: each site is shown with the user its token signs in as, and a Remove button
- and the token itself is never shown, and never sent to the browser
- and Remove forgets that site's token and leaves the others
- and saving a token for a site already in the list replaces the one it had

[test: lists each site with who its token signs in as, never the token, each with Remove : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraWikiDialog.test.tsx#L263 ]
[test: a saved token replaces the site's last one, and can be removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L217 ]
[test: the list of sites names who each token signs in as and never carries a token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L42 ]
[test: a second token for a site replaces the first and leaves the other sites alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L85 ]
[test: forgetting a site keeps the rest, and forgetting the last one removes the file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L99 ]

## S4: Tokens stay on this device @v1 [proposed]

- Given: a token saved in Settings → Jira
- When: the app keeps it
- Then: it is kept on this device only: in a file only the user can read, or in the OS key store in the desktop app
- and it is never written to settings.yaml or the data repo
- and tokens for two sites saved at the same moment are both kept

[test: a token lands in the kind's owner-only file under the app home and is found by its site : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L69 ]
[test: two tokens saved at the same moment are both kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L173 ]
[test: a read that started before a save does not bring the old list back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L188 ]
[test: tokens for several sites saved at once are all kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L58 ]

## S5: Jira is on while the plugin is on @v1 [proposed]

- Given: Settings → Plugins, with the Jira plugin listed, off on a fresh device
- When: the user turns the plugin on
- Then: Settings → Jira appears, and the folder's ⋯ menu offers the Jira import
- and turning it off removes both, and the plugin's routes answer "not found"
- and a device that had Jira switched on before the move has the plugin on after it, without being asked
- and the tokens a site already has are kept while the plugin is off

## S6: The plugin reads issues for the app's import @v1 [proposed]

- Given: the plugin is on and a site has a token
- When: Import from Jira/Wiki is given an issue's url on that site
- Then: the app asks the plugin for the issue, and the plugin reads it with that site's token
- and the plugin answers with the issue's key, url and text: its description, its other text fields by name, its sub-tasks and comments
- and with the plugin off the import takes Confluence pages only, and says a Jira url is not one it can read

## S7: The plugin pauses between its calls to Jira @v1 [proposed]

- Given: Settings → Jira, with "Pause between calls", 1.5 seconds by default
- When: an import reads several issues from one site
- Then: each call to that site waits until the pause has passed since the last one ended
- and the first call to a site, and calls to different sites, do not wait
- and a pause of 0 waits for nothing
- and a value that is not a number from 0 to the longest pause allowed is refused

## S8: Jira says it is being asked too often @v1 [proposed]

- Given: an import reading an issue
- When: Jira answers "too many requests" and says how long to wait
- Then: the plugin waits that long and asks once more
- and a second refusal, or a wait longer than a minute, ends the import with one sentence saying Jira is busy and when to try again
- and nothing is written

## S9: Tokens saved before the move still count @v1 [proposed]

- Given: a device with Jira tokens saved by a version of the app that had Jira built in
- When: the app is updated and the plugin is on
- Then: Settings → Jira lists the same sites, and the import reads their issues without a new token

## S10: Not in the demo or the hosted app @v1 [proposed]

- Given: the demo, or the hosted app
- When: the user opens Settings or a folder's ⋯ menu
- Then: there is no Jira section and no Jira import, and the plugin's routes refuse
