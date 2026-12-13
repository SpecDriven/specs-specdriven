# Jira Plugin

**Created by:** David Vydra

**Updated by:** David Vydra

Jira is a plugin named `jira`, kept in https://github.com/SpecDriven/plugins and installed from the SpecDriven marketplace. It was built into the app up to 0.1.324; an app that had Jira on installs the plugin by itself. It holds the Jira token form under Settings → Jira and reads Jira issues for the app's Import from Jira/Wiki (jira-wiki-import.feature.md), which stays in the app.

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

[test: a token Jira accepts is kept, owner-only, and listed without the token : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L184 ]
[test: a token Jira refuses, or that names nobody, is not kept : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L197 ]
[test: a blank token or a url that is no site is refused before Jira is asked : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L207 ]
[test: offers the url and token fields, the token as a password, and says where to make a token : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L76 ]

## S2: A site can be named by any of its issue urls @v1 [proposed]

- Given: Settings → Jira
- When: the user pastes an issue's url instead of the site's url
- Then: the token is kept for the site that issue is on
- and a site under a path, like https://acme.com/jira, keeps the path
- and two urls that differ only in upper and lower case are the same site

[test: a bare site url, or any issue url of it, normalized : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L47 ]
[test: two urls are the same site by origin and context path, whatever the case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L54 ]
[test: a site named by one of its issue urls is kept as the site : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L213 ]

## S3: Saved sites are listed, never their tokens @v1 [proposed]

- Given: Settings → Jira, with a token saved for one or more sites
- When: the user looks at the list
- Then: each site is shown with the user its token signs in as, and a Remove button
- and the token itself is never shown, and never sent to the browser
- and Remove forgets that site's token and leaves the others
- and saving a token for a site already in the list replaces the one it had

[test: the section holds the token form and says what a token is for : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L60 ]
[test: lists each site with who its token signs in as, never the token, each with Remove : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L67 ]
[test: a saved token replaces the site's last one, and can be removed : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L219 ]
[test: the list of sites names who each token signs in as and never carries a token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L45 ]
[test: a second token for a site replaces the first and leaves the other sites alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L88 ]
[test: forgetting a site keeps the rest, and forgetting the last one removes the file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L102 ]

## S4: Tokens stay on this device @v1 [proposed]

- Given: a token saved in Settings → Jira
- When: the app keeps it
- Then: it is kept on this device only: in a file only the user can read, or in the OS key store in the desktop app
- and it is never written to settings.yaml or the data repo
- and tokens for two sites saved at the same moment are both kept

[test: a token lands in the kind's owner-only file under the app home and is found by its site : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L72 ]
[test: two tokens saved at the same moment are both kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L176 ]
[test: a read that started before a save does not bring the old list back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L191 ]
[test: tokens for several sites saved at once are all kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L61 ]

## S5: Jira is on while the plugin is on @v1 [proposed]

- Given: the Jira plugin, installed from the marketplace in Settings → Plugins
- When: the user turns the plugin on
- Then: Settings → Jira appears, and the folder's ⋯ menu offers the Jira import
- and turning it off removes both, and the plugin's routes answer "not found"
- and the tokens a site already has are kept while the plugin is off

[test: its routes and its reader are there while it is on, and gone while it is off : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L494 ]
[test: the tokens a site has are kept while it is off : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L509 ]
[test: the browser half goes by the id package.json names : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L34 ]
[test: there while the plugin is on, after qTest and before Confluence, and gone with it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L39 ]

## S6: The plugin reads issues for the app's import @v1 [proposed]

- Given: the plugin is on and a site has a token
- When: Import from Jira/Wiki is given an issue's url on that site
- Then: the app asks the plugin for the issue, and the plugin reads it with that site's token
- and the plugin answers with the issue's key, url and text: its description, its other text fields by name, its sub-tasks and comments
- and with the plugin off the import takes Confluence pages only, and answers a Jira url with "Jira is off; turn on the Jira plugin in Settings → Plugins."

[test: an issue with only a summary is one line, and each part it has is named in turn : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L243 ]
[test: names the sites with a token, and reads an issue as markdown : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L268 ]
[test: a site without a token, and an issue Jira does not have, say so with the status to answer : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L288 ]
[test: an import reads its Jira issues through the plugin : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L299 ]

## S7: The plugin pauses between its calls to Jira @v1 [proposed]

- Given: Settings → Jira, with "Pause between calls", 1.5 seconds by default
- When: an import reads several issues from one site
- Then: the calls to that site go one at a time, each waiting until the pause has passed since the last one ended
- and the first call to a site, and calls to different sites, do not wait
- and a pause of 0 waits for nothing
- and a value that is not a number from 0 to 60 is refused, and the pause kept stays
- and a pause saved is kept by the very next call

[test: each call to a site waits what is left of the pause since its last call ended : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L52 ]
[test: a site's first call, and calls to different sites, do not wait : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L70 ]
[test: a pause of 0 waits for nothing, and an unusable one is the default : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L79 ]
[test: calls asked together go to a site one at a time, in the order asked, and a failed one does not stop the rest : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L93 ]
[test: the clock handed in is the one the calls wait by, and none is the wall clock : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L109 ]
[test: the pause is 1.5 seconds until one is saved, and the one saved is what the calls keep : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L332 ]
[test: a pause that is not a number from 0 to 60 is refused, and the one kept stays : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L355 ]
[test: the issues of one import are read one after another, a pause apart : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L366 ]
[test: the pause routes are the plugin's, and refused in the hosted app : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L390 ]
[test: a number field holding the pause in seconds, from 0 to 60, in the section under the tokens : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L105 ]
[test: the pause shown is the one the plugin keeps, the default when it cannot be read : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L117 ]
[test: a pause typed is sent to the plugin, and what it refuses is said : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L127 ]

## S8: Jira says it is being asked too often @v1 [proposed]

- Given: an import reading an issue
- When: Jira answers "too many requests" and says how long to wait
- Then: the plugin waits that long and asks once more, and the site's other calls wait behind it
- and a second refusal, a wait longer than a minute, or no wait named, ends the import with one sentence saying Jira is busy and when to try again
- and no agent is asked, and nothing is written
- and a token check Jira is too busy for says the same, and the token is not kept

[test: a wait Jira names is sat out, and the issue is asked for once more : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L411 ]
[test: the site's other calls wait behind the one sitting out Jira's wait : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L422 ]
[test: a second refusal ends with Jira is busy and when to try again : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L431 ]
[test: a wait longer than a minute, or none named, is not sat out : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L439 ]
[test: an import Jira is too busy for names the url, asks no agent and writes nothing : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L457 ]
[test: a token check Jira is too busy for is said, and the token is not kept : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L480 ]
[test: a wait Jira names is read from seconds or a date, and said in seconds or minutes : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPace.test.ts#L117 ]

## S9: Tokens saved before the move still count @v1 [proposed]

- Given: a device with Jira tokens saved by a version of the app that had Jira built in
- When: the app is updated and the plugin is installed and on
- Then: Settings → Jira lists the same sites, and the import reads their issues without a new token

[test: a token saved while Jira was built in is still listed : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L228 ]

## S10: Not in the demo or the hosted app @v1 [proposed]

- Given: the demo, or the hosted app
- When: the user opens Settings or a folder's ⋯ menu
- Then: there is no Jira section and no Jira import, and the plugin's routes refuse

[test: the hosted app refuses the token routes and reads no Jira : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L519 ]
[test: the demo reads no Jira : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPlugin.test.ts#L530 ]
[test: not in the demo or the hosted app : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPluginSettings.test.tsx#L49 ]

## S11: An app that had Jira on installs it from the marketplace @v1 [proposed]

- Given: Jira was on — in a folder's plugins, or by the switch Settings → Jira had before plugins — and the app no longer has Jira built in (after 0.1.324)
- When: the app starts and finds Jira is not installed
- Then: it installs Jira from the SpecDriven marketplace, as Settings → Plugins would, and Jira is on where it was
- and the tokens saved before still count, and so does the pause between calls
- and it does so once: a Jira removed from Settings → Plugins stays removed
- and a start that cannot reach the marketplace, or finds no Jira in it, installs nothing, says so in the log, and tries again next start
- and an app that never had Jira on installs nothing: Jira is there to install from the marketplace in Settings → Plugins
- and neither the hosted app nor the demo installs anything this way

[test: Jira on from when it was built in — by its old switch, or on a folder's list — installs it, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L135 ]
[test: a start with Jira on from when it was built in installs it, mounts it and reads Jira for the import again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L265 ]
[test: an app that never had Jira on installs nothing, and lists no Jira plugin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L281 ]
