# Jira Plugin

**Created by:** David Vydra

**Updated by:** David Vydra

Jira integration will be hosted as a plugin in https://github.com/SpecDriven/plugins.
One plugin can serve both Data Center and Jira Cloud, since the API calls match and only sign-in, token checking, and issue-link parsing differ.

Must support throttling similar to the way its done for Confluence.

## S1: A Jira token is kept per site on this device @v1 [proposed]

**Created by:** David Vydra

**Updated by:** David Vydra

- Given: Settings → Jira
- When: the user enters the Jira site's url (or any issue url of it) and a
  personal access token — made in Jira under the profile → Personal Access
  Tokens — and presses "Save token"
- Then: the token is checked against the site before it is kept: Jira says
  who it signs in as, and a token Jira refuses, or that names nobody, is not
  kept and the form says why
- and the site is listed with the user the token signs in as, never the
  token itself, with a Remove button
- and saving a token for a site that already has one replaces it
- and tokens for two sites saved at the same moment are both kept
- and the token is kept on this device only: an owner-only file, or the OS
  key store in the desktop app — never settings.yaml or the data repo

[test: a token Jira accepts is kept, owner-only, and listed without the token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L188 ]
[test: a token Jira refuses, or that names nobody, is not kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L201 ]
[test: a blank token or a url that is no site is refused before Jira is asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L211 ]
[test: a saved token replaces the site's last one, and can be removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L217 ]
[test: lists each site with who its token signs in as, never the token, each with Remove : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraWikiDialog.test.tsx#L263 ]
[test: offers the url and token fields, the token as a password : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraWikiDialog.test.tsx#L272 ]
[test: a bare site url, or any issue url of it, normalized : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L47 ]
[test: two urls are the same site by origin and context path, whatever the case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraUrl.test.ts#L54 ]
[test: a token lands in the kind's owner-only file under the app home and is found by its site : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L69 ]
[test: a second token for a site replaces the first and leaves the other sites alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L85 ]
[test: forgetting a site keeps the rest, and forgetting the last one removes the file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L99 ]
[test: two tokens saved at the same moment are both kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L173 ]
[test: a read that started before a save does not bring the old list back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L188 ]
[test: the list of sites names who each token signs in as and never carries a token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L42 ]
[test: tokens for several sites saved at once are all kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L58 ]
