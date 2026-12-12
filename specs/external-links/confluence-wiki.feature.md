# Confluence wiki

A feature can be published as a page of a Confluence Server or Data Center
wiki (REST API 7.19), as a child of a parent page the user names by its url —
`https://wiki.acme.com/spaces/ABC/pages/99999/Parent+Page`,
`…/pages/viewpage.action?pageId=99999` or `…/display/ABC/Parent+Page`. The
wiki is reached with a personal access token, one per wiki, kept on the
user's device and never in the data repo.

Confluence is switched on in Settings, off until then. While it is off there
is no "Publish to Confluence…" anywhere, the publish routes refuse, and an
agent session is handed no Confluence server; a token saved before is kept
and counts again the moment Confluence is switched back on.

Once published, the feature links its page the way it links its ticket and
its qTest test case (external-links/qtest-test-cases.feature.md): one
`[Confluence:<page id>](<page url>)` line under the feature's heading, held
in the feature's Automerge document and written into the `.feature.md` while
"Publish external links" is on. Publishing again updates that page.

A wiki the app cannot reach through its API — no personal access tokens, a
network that keeps it out — is published to by hand: "Publish to" in the
dialog offers a file in the wiki's place, the page as an HTML file to copy
into Confluence.

How a page is laid out is a template: the app's built-in one, until the data
repo keeps its own, edited in Settings → Confluence and shared with everyone
who publishes from the repo.

## S1: A Confluence token is kept per wiki on this device @v1 [proposed]

- Given: Settings → Confluence
- When: the user enters the wiki's url (or any page url of it) and a personal
  access token, and presses "Save token"
- Then: the token is checked against the wiki's current user before it is
  kept; a token the wiki refuses, or answers as the anonymous user, is not
  kept and the form says why
- and the wiki is listed with the user the token signs in as, never the token
  itself, with a Remove button
- and saving a token for a wiki that already has one replaces it
- and tokens for two wikis saved at the same moment are both kept
- and the token is kept on this device only: an owner-only file, or the OS
  key store in the desktop app — never settings.yaml or the data repo

[test: a token Confluence accepts is kept, owner-only, and listed without the token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L314 ]
[test: a token Confluence refuses, or answers as anonymous, is not kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L324 ]
[test: a blank token or a url that is no wiki is refused before Confluence is asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L334 ]
[test: a saved token replaces the wiki's last one, and can be removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L340 ]
[test: lists each wiki with who its token signs in as, never the token, each with Remove : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L280 ]
[test: offers the url and token fields, the token as a password : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L288 ]
[test: a bare wiki url, or any page of it, normalized : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L66 ]
[test: two urls are the same wiki by origin and context path, whatever the case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L73 ]
[test: each kind keeps its own file, and a kind gives the same store every time : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L118 ]
[test: two tokens saved at the same moment are both kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L176 ]

## S2: Confluence is reserved for the page link @v1 [proposed]

- Given: the ticket fields, or Settings → Project management
- When: the user names "Confluence" as the ticket's tool
- Then: it is refused — a ticket written under Confluence would read back as
  the published page

[test: Confluence can't be a ticket tool, where it would read back as the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L106 ]

## S3: Each scenario is numbered and can be linked to @v1 [proposed]

- Given: a feature being published
- When: the page is written
- Then: each scenario's heading leads with its number, S1, S2, …, as on its
  card in the app
- and the number is an anchor on the page and a link to itself, so a reader
  clicks it to get a deep link to that scenario to share
- and a page of the published scenarios only keeps the numbers the app
  shows, so S3 is the same scenario in the app and in the wiki
- and a draft, which has no number in the app, has none on the page

[test: each scenario leads with its number, an anchor linking to itself, as in the app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L182 ]

## S4: Publish a feature to Confluence @v1 [proposed]

- Given: a feature is open and this device holds a token for the wiki
- When: the user picks "Publish to Confluence…" in the feature's ⋯ menu,
  pastes the parent page's url, chooses "All scenarios" or "Published
  scenarios only", and presses Publish
- Then: the feature becomes a page titled with the feature's name, a child of
  the parent page, in the parent's space
- and the feature links the page: a Confluence chip in the feature header
  opens it, and the toast offers "Open page"
- and the dialog offers, next time, the parent page that feature was last
  published under: each feature keeps its own, as features may live under
  different parent pages, recorded in the feature's Automerge document only
  — never in the `.feature.md` or this device's settings
- and Publish waits for a page url on a wiki with a token, and says what is
  missing; what Confluence refuses (no such page, a token it no longer
  accepts, a space the token cannot write to) is shown as one sentence

[test: creates the page under the parent, links it from the feature and remembers the parent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L351 ]
[test: each feature remembers the parent it was last published under : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L383 ]
[test: a /display/ parent url is found by its title : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L456 ]
[test: what cannot be published says why : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L592 ]
[test: a token Confluence no longer accepts is reported as such : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L607 ]
[test: a modal dialog with the parent url, the two scopes and Publish : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L30 ]
[test: Publish waits for a page url on a wiki with a token, and says what is missing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L94 ]
[test: reads the /spaces/KEY/pages/ID form, title or not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L10 ]
[test: keeps a context path and a port in the wiki's base : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L23 ]
[test: reads viewpage.action?pageId= and the short /pages/ID : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L30 ]
[test: reads /display/KEY/Title as a title to look up, + and %20 as spaces : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L38 ]
[test: is null for what names no page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L49 ]

## S5: Publishing again updates the page @v1 [proposed]

- Given: a feature that was published before
- When: the user publishes it again
- Then: the page it links gets a new version rather than a second page;
  under a different parent page, the page moves there
- and when the linked page was deleted, or the feature links none, a page of
  the same title under the parent is updated, else a new one is created
- and a page of the same title elsewhere in the space is not taken over: the
  publish is refused, naming that page
- and a publish asks the wiki for little, so a folder's worth of pages stays
  under its rate limit: a feature that links no page is created straight
  away, and its title is looked up — one page at most — only when Confluence
  refuses the create; a create refused for any other reason fails as it did
- and the linked page is read by its id, and each read asks only for the
  parts of the page the publish uses
- and the parent page is looked up once for a run of publishes under it: it
  is remembered for five minutes, and asked for again once a publish under
  it is refused the way a moved or deleted parent would explain

[test: publishing again updates the page it links, as a new version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L405 ]
[test: the linked page moves under a new parent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L421 ]
[test: a linked page that was deleted is found again by its title, or created anew : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L429 ]
[test: a page of the same title under the parent is updated rather than duplicated : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L438 ]
[test: a page of the same title elsewhere in the space is not taken over : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L446 ]
[test: a first publish creates the page without looking its title up first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L464 ]
[test: a title already taken is looked up only once Confluence refuses the create : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L475 ]
[test: a create Confluence refuses for another reason fails as it did, and is logged : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L492 ]
[test: publishing again reads the linked page by its id, without what is above it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L504 ]
[test: the parent page is looked up once for a run of publishes under it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L515 ]
[test: a remembered parent is looked up again after five minutes, or once a publish under it is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L530 ]
[test: a feature published before says publishing again updates its page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L52 ]
[test: a page url lies on its wiki, and not on another : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceUrl.test.ts#L79 ]

## S6: Publishing is off in the hosted app @v1 [proposed]

- Given: the hosted app
- When: the user opens a feature's ⋯ menu or Settings
- Then: there is no "Publish to Confluence…" and no Confluence section, and
  the server refuses the Confluence routes — the hosted app keeps no device
  secrets

[test: the hosted app refuses Confluence altogether : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L641 ]

## S7: The Confluence line in the feature file @v1 [proposed]

- Given: a feature published to Confluence
- When: the user looks at its `.feature.md`
- Then: a `[Confluence:<page id>](<page url>)` line sits under the heading,
  after the ticket and qTest lines
- and with "Publish external links" off the file has no such line, but the
  feature's document keeps the link and the chip still shows
- and the line belongs to the feature: under a scenario heading it is
  ordinary content
- and teammates' edits to the line merge like the ticket link's: replaced
  whole, the side that changed it wins

[test: is lifted into confluence, beside the ticket and the test case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L70 ]
[test: survives a round trip, written after the ticket and test case whatever the order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L78 ]
[test: is the page and never the ticket, whatever its case : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L84 ]
[test: under a scenario heading it is content, not the scenario's ticket : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L93 ]
[test: is left out with the other links when links are not written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L101 ]
[test: holds the page link and projects it back, or leaves it out with links off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L113 ]
[test: reconcile sets, replaces and clears it — and a no-op stays one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L123 ]
[test: a three-way merge keeps the side that changed it, ours when both did : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L143 ]
[test: writes the line while links are published; with links off the editor still sees it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L156 ]
[test: a file in the other form is not drift; an edited page link is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceLinks.test.ts#L168 ]
[test: with Publish external links off the file has no line, but the feature keeps the link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L584 ]

## S8: What the page contains @v1 [proposed]

- Given: a feature being published
- When: the page is written
- Then: it holds the feature's Jira number first, before anything else —
  "Jira:" and each of the feature's Jira tickets as a link named by its
  number, ABC-123; no line when it has none, and a ticket in another tool is
  not shown — then the feature's description, then each scenario in scope
  under its number and name, with its steps and links to its tests, named
  after the test
- and a scenario's status and version are not shown on the page
- and "Published scenarios only" leaves the proposed and draft ones out
- and markdown reads as it does in the app: emphasis, lists and task items,
  quotes, tables, links, and code blocks as Confluence code blocks
- and an image on the web is shown by its url; one stored in the app, which
  Confluence cannot reach by url, is uploaded as the page's attachment and
  shown from there, named by the bytes it holds: its stored name while the
  file is as it was stored (the name carries a hash of it), else its stem
  with the hash of the bytes it holds now — a file edited in place keeps its
  name in the repo, and the page must show the edit. An attachment already
  there under the name is the same file and is left alone. A failed upload
  leaves the page published, with a warning
- and everything taken from the feature is escaped, and a link to anything
  but a web, mail or relative address stays text
- and that is the page the built-in template lays out; a data repo with a
  template of its own lays its pages out by that ("The page's layout is a
  template, edited in Settings")

[test: description, then each scenario with its steps and tests, no status or version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L142 ]
[test: the feature's Jira number comes first, linked; other tickets and none leave no line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L154 ]
[test: published only leaves the rest out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L173 ]
[test: a draft shows no status or version, and a scenario name is escaped : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L195 ]
[test: says so when no scenario is in scope : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L203 ]
[test: escapes text, attributes included : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L42 ]
[test: bold, italic, strike and code : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L47 ]
[test: links only to safe destinations; a javascript url stays text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L69 ]
[test: a bare url is a link, its trailing punctuation left outside : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L76 ]
[test: a test reference is a link named after the test : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L81 ]
[test: an image on the web is embedded by url; one the app stores as the page's attachment : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L87 ]
[test: names each stored image a page shows once, in order; escaped text is not one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L322 ]
[test: the images a page shows are uploaded as its attachments, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L655 ]
[test: a page whose images cannot be attached is still published, with a warning : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L723 ]
[test: several images go up in one upload : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L678 ]
[test: an image edited in place since it was stored is attached again under the name its bytes earn : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L694 ]
[test: renames the attachments it is told to, every use of each, and leaves the rest : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L331 ]
[test: a stored name while the bytes are the ones it was given for; its stem with their hash once they differ : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L63 ]
[test: paragraphs keep their soft breaks : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L99 ]
[test: headings are shifted under the heading they sit in, at most h6 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L103 ]
[test: lists, task items, quotes and rules : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L107 ]
[test: a list item indented under another is a list inside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L114 ]
[test: tables, with a header row : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L124 ]
[test: fenced code is a code macro, CDATA kept whole : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L130 ]
[test: published only leaves the proposed scenarios out of the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L559 ]

## S9: Changes made in Confluence are not overwritten unnoticed @v1 [proposed]

- Given: a feature published before, whose page has since been changed in
  Confluence itself — its version there is past the one the app last wrote
- When: the user publishes it again
- Then: the publish stops before writing, and the dialog says the page was
  changed in Confluence since it was last published from here — its version,
  who made it and when, as Confluence reports them — with a link to the page
  and "Publish anyway", which replaces those changes with the feature
- and the page's version is recorded in the feature's document after each
  publish, never in the `.feature.md`, so a teammate's publish recorded
  there is no conflict, and saving the file leaves the record alone
- and a page published before versions were recorded is updated as before,
  and the record starts with that publish
- and each version the app writes carries "Published from SpecDriven" in the
  page's history, so a version made by hand stands out there
- and a page changed between the check and the update is refused by
  Confluence itself, and the publish says so without replacing anything

[test: publishing records the page's version in the feature's document : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L883 ]
[test: a page changed in Confluence since the last publish is not overwritten without confirmation : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L895 ]
[test: Publish anyway replaces the changes and records the new version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L916 ]
[test: a version recorded by a teammate's publish is no conflict : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L930 ]
[test: a page published before versions were recorded publishes and starts recording : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L943 ]
[test: the app's versions carry a message in the page history : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L970 ]
[test: saving the file keeps the recorded version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L979 ]
[test: a page changed between the version check and the update is reported, not replaced : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L986 ]
[test: says who changed the page in Confluence and offers to publish anyway : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L68 ]

## S10: A failed publish shows what Confluence answered, and is logged @v1 [proposed]

- Given: a feature is open and this device holds a token for the wiki
- When: a publish fails because Confluence answers with an error (a server
  error such as HTTP 500, a refusal, something that is not JSON) or cannot be
  reached at all
- Then: the dialog shows the failure as one line, and clicking it opens a
  detail box: the request (method and url, never the token), Confluence's
  status, its content type, when it failed, and what Confluence answered —
  an HTML error page read as text, a long answer cut to a readable length
- and a wiki that could not be reached says there was no answer, and why
- and the same failure is recorded in the app's log under the "confluence"
  component — server errors and unreachable wikis as errors, refusals
  Confluence explains as warnings — and "Open in Observability" in the detail
  box opens the Observability page narrowed to it
- and a failure the app finds before asking Confluence (no token, a url that
  names no page) stays a plain sentence with no detail box

[test: answers the request, the status and Confluence's answer as details : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1028 ]
[test: is recorded in the log under confluence, with what Confluence answered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1047 ]
[test: a refusal Confluence explains is logged as a warning : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1064 ]
[test: an unreachable wiki is logged with the network error, and no status : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1073 ]
[test: a long answer is cut to a readable length : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1087 ]
[test: shows the error as a line that opens the details on click, and closes them again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFailureDetails.test.tsx#L93 ]
[test: an unreachable wiki says there was no answer, and shows no body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFailureDetails.test.tsx#L120 ]
[test: an error without details stays plain text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFailureDetails.test.tsx#L133 ]

## S11: Publish a folder's features to Confluence @v1 [proposed]

- Given: a folder of features, and this device holds a token for the wiki
- When: the user picks "Publish to Confluence…" in the folder's ⋯ menu,
  pastes the parent page's url, chooses "All scenarios" or "Published
  scenarios only", and presses Publish
- Then: each feature under the folder, its subfolders' included, becomes its
  own page under the parent page — flat, in the sidebar's order — exactly as
  publishing it from its own ⋯ menu would: a feature published before
  updates its page, and each feature links its page and remembers the parent
- and the dialog lists the features, each checked, with whether it updates
  its page or makes a new one; the user can leave some out
- and the parent offered is the one most of the folder's features were last
  published under
- and each feature's row says how its publish went as it goes: published or
  updated with a link to the page, changed in Confluence since the last
  publish, or what failed — a failure of one feature does not stop the rest
- and pages changed in Confluence are left alone until the user presses
  "Publish anyway", which replaces those pages only
- and a failure every feature would meet — a token Confluence refuses, a
  wiki that does not answer — stops the run there
- and once every checked feature is published the dialog closes and a toast
  says how many pages were published and updated
- and the hosted app and the demo offer no such menu entry, and the server
  refuses the folder's Confluence route there

[test: a folder lists its features, its subfolders' too, with the page each links and its last parent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L617 ]
[test: the hosted app refuses Confluence altogether : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L641 ]
[test: a modal dialog with the parent url, the two scopes and each feature checked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L170 ]
[test: waits for the folder's features, and says when there are none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L187 ]
[test: Publish waits for a page url on a wiki with a token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L193 ]
[test: offers the parent most of the folder's features were last published under : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L214 ]
[test: publishes each feature in turn, forcing only the conflicts the user chose to replace : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L229 ]
[test: stops at a failure every feature would meet, a refused token or a wiki with no answer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L253 ]
[test: Publish sends the checked features not yet published in this run : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L271 ]

## S12: An agent session can read the wiki @v1 [proposed]

- Given: this device holds a token for a wiki (S1)
- When: a coding agent session starts — in the agent pane, on Claude or Codex
- Then: the app hands the session an MCP server of its own,
  `specdriven-confluence`, with three read-only tools: `get_page` (a
  page's title and body as markdown, by its link or its id), `search_pages`
  (the pages whose text matches words or a phrase, within one space when
  asked) and `list_children` (the pages under a page)
- and the server reads the tokens from the app's own token file on every
  call — a token saved while the session runs counts at once — and no token
  is handed to the agent itself: the agent learns the wikis' urls, never a
  token
- and without a token for any wiki the session gets no such server; the demo
  and the hosted app hand out none
- and the agent's own permission rules cover the tools as they cover any
  other: in a mode that asks, the first call raises the pane's permission
  card

[test: no wiki token, no server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L79 ]
[test: a saved token brings the Confluence server, run from the app's source with its token file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L95 ]
[test: the demo and the hosted app hand out none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L109 ]
[test: a saved wiki token hands the provider the Confluence MCP server; none, nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L944 ]
[test: three read-only tools, under the server's name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L217 ]
[test: the instructions name the saved wikis, never a token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L208 ]
[test: no token saved is said in so many words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L152 ]
[test: one wiki needs no base; several do, and the message lists them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L156 ]

## S13: The agent reads a page by its link @v1 [proposed]

- Given: an agent session with the wiki server
- When: the agent calls `get_page` with a page's link —
  `…/spaces/KEY/pages/ID/Title`, `…/pages/viewpage.action?pageId=ID` or
  `…/display/KEY/Title` — or with a page id, and the wiki's url when several
  wikis are saved
- Then: it gets the page's title, url, id, space and version, then the body
  as markdown — the export view, macros expanded, as "Import from
  Jira/Wiki" reads it — cut at 60,000 characters with a line saying so
- and a page the wiki has not, a link to a wiki without a token, a link that
  names no page, or a token the wiki rejects comes back as the tool's
  refusal in one sentence, never as a broken session

[test: get_page reads a page by its link as markdown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L226 ]
[test: get_page reads a page by id, and by its title url : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L239 ]
[test: a page Confluence has not is a refusal, not a crash : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L245 ]
[test: a rejected token is said as Confluence's refusal : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L255 ]
[test: a page url picks its wiki and names the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L163 ]
[test: an id names a page on the one wiki, or on base : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L173 ]
[test: a long page is cut and says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L183 ]
[test: a page says where it is before what it says : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L202 ]

## S14: Searching the wiki, and walking it, from the agent @v1 [proposed]

- Given: an agent session with the wiki server
- When: the agent calls `search_pages` with words or a phrase, a space key
  to narrow to and how many pages at most; or `list_children` with a page's
  link or id
- Then: it gets a list of pages — each a link with its title, id, space and
  who last changed it when the wiki says — the pages whose text matches, in
  the wiki's own ranking (CQL `text ~`), or the pages directly under the
  page, in the wiki's order, following the wiki's pages of results up to the
  limit
- and an empty answer says so in one line

[test: search_pages finds pages by text, within a space when asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L262 ]
[test: list_children lists the pages under a page, following Confluence's pages of results : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L274 ]
[test: hits are a list of links, with who changed them when known : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L189 ]

## S15: A terminal session uses the same server @v1 [proposed]

- Given: the app runs from a checkout, with a wiki token saved
- When: the user registers the server with their agent's command line —
  `claude mcp add specdriven-confluence -- bun <checkout>/src/mcp/confluence.ts`
- Then: that session has the same three tools, reading the same token file
  (`~/.specdriven/confluence-tokens.json`);
  `SPECDRIVEN_CONFLUENCE_TOKENS_FILE` in its environment names another file
- and over stdio nothing the server or the app's modules print reaches the
  agent as protocol: everything the console would say goes to stderr

[test: over stdio, as an agent starts it, the tokens come from the file the environment names : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L313 ]
[test: the environment names it, else the app's own file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L300 ]
[test: a missing or corrupt file is no wikis; a good one its records : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpConfluence.test.ts#L305 ]

## S16: The desktop app lends its tokens only while it runs @v1 [proposed]

- Given: the desktop app, which keeps the tokens OS-encrypted
- When: an agent session starts
- Then: the app writes the wikis and their tokens to an owner-only file in
  its own data folder (`confluence-tokens.mcp.json`) and starts the server
  from its own bundle, run as node, pointed at that file
- and the file follows the tokens — one saved or removed rewrites it — and is
  removed when the app quits
- and a session of the web server points the server at the app's own token
  file instead

[test: the desktop app says how to run it and where the tokens are : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L118 ]
[test: the desktop app's export is the records, tokens included, owner-only, and follows every change : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L132 ]

## S17: Confluence is switched on in Settings @v1 [proposed]

- Given: Settings → Confluence
- When: the user looks at it on a fresh device
- Then: Confluence is off — the switch is the one the Aha! import uses, off
  until the user turns it on, stored only when on (an absent setting is off),
  and a value that is not a boolean is refused
- and while it is off there is no "Publish to Confluence…" in a feature's ⋯
  menu or a folder's, and the Confluence section shows only the switch, not the
  token list
- and the publish route and the folder's Confluence route refuse with 403
  while it is off, even with a token saved, and nothing is written to the wiki
- and an agent session started while it is off is handed no Confluence server,
  even with a token saved (external-links/confluence-wiki — "An agent session
  can read the wiki")
- and a token saved before counts again as soon as it is switched back on: the
  switch gates the feature, never the tokens

[test: off by default, a fresh device refuses publish and the folder route : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L750 ]
[test: switched off refuses both routes, even with a saved token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L760 ]
[test: Confluence switched off in Settings hands out none, even with a saved token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L83 ]
[test: Confluence absent from Settings (the default) hands out none, even with a saved token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L89 ]
[test: Confluence is off until switched on, and off is stored as an absent key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/jiraImport.test.ts#L389 ]

## S18: Publish a feature to a file @v1 [proposed]

- Given: a feature is open and Confluence is switched on in Settings — with
  or without a token for the wiki, which may not let the app in through its
  API at all
- When: the user picks "Publish to Confluence…" in the feature's ⋯ menu,
  chooses "A file" under "Publish to" in place of "Confluence", chooses "All
  scenarios" or "Published scenarios only", and presses "Save file"
- Then: the page is saved as one HTML file named after the feature's own
  file (`quote-policy.html`) — the browser's download, or the desktop app's
  save dialog — and a toast names it
- and the dialog asks for no parent page and no token, nothing is sent to
  the wiki, and the feature is left as it was: it links no page and records
  no version
- and the file holds what the wiki's page would (S8): the description, then
  each scenario in scope under its number and name — a code block as
  preformatted text, a scenario's number as plain text
- and the file stands on its own: an image the app stores is embedded in it;
  one the data repo has not got shows as its alt text, and the toast names it
- and the file opens with how to bring it into Confluence — create a page
  there titled with the feature's name, copy the page, paste it into the
  editor — and a "Copy page" button that copies the page alone, without that
  note or the title
- and the dialog opens on the target chosen last on this device: Confluence
  until a file was chosen
- and the file's route refuses while Confluence is switched off, and in the
  hosted app

[test: a feature is answered as an HTML file of its page, with no token and nothing asked of Confluence : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L798 ]
[test: published only leaves the proposed scenarios out of the file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L819 ]
[test: the images the app stores are embedded in the file, and one it has not is named : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L827 ]
[test: a file is refused while Confluence is off, and in the hosted app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L866 ]
[test: a code macro is a pre, its language kept and its text escaped : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L30 ]
[test: what a code block says is text, even when it reads as a macro : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L38 ]
[test: an image on the web keeps its url; one the app stores is embedded, or its alt text when not stored : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L45 ]
[test: a feature's page keeps its numbers, tables and lists, with no Confluence macro left : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L58 ]
[test: holds the title, how to bring the page into Confluence, and the body alone to copy : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L90 ]
[test: is named after the feature's own file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L104 ]
[test: offers Confluence or a file to publish to, Confluence until a file was chosen : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L108 ]
[test: a file asks for no parent page and no token, and Save file is ready : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L119 ]
[test: the saved file takes the name the server gave it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L142 ]
[test: the dialog opens on the target chosen last on this device, Confluence until a file was chosen : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFileSave.test.ts#L88 ]
[test: the file the server answers is handed to the browser to save under its name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFileSave.test.ts#L99 ]
[test: a file is saved through a link clicked for the user, gone again afterwards : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFileSave.test.ts#L115 ]
[test: a file the server refuses is said in its words, and nothing is saved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFileSave.test.ts#L138 ]

## S19: Publish a folder's features to files @v1 [proposed]

- Given: a folder of features, and Confluence is switched on in Settings
- When: the user picks "Publish to Confluence…" in the folder's ⋯ menu,
  chooses "A file" under "Publish to", leaves the features to publish
  checked, and presses "Save 2 files"
- Then: the checked features are saved as one zip named after the folder
  (`billing-confluence.zip`), each feature its own HTML file, as publishing
  it to a file from its own ⋯ menu writes it (S18), under the path it has
  within the folder (`invoices.html`, `tax/vat.html`)
- and the dialog asks for no parent page and no token, and a feature's row
  says neither "New page" nor that it updates its page: a file is neither
- and nothing is sent to the wiki and no feature is changed; a toast names
  the zip and says how many pages it holds
- and the folder's file route refuses while Confluence is switched off, and
  in the hosted app

[test: a folder is answered as a zip, each feature its own file under its path in the folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L841 ]
[test: a file is refused while Confluence is off, and in the hosted app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L866 ]
[test: files ask for no parent page or token, each feature is checked, and Save says how many files : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L199 ]
[test: a folder's zip is saved as a zip, and an image left out is said beside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFileSave.test.ts#L121 ]

## S20: Publishing pauses between its calls to the wiki @v1 [proposed]

- Given: Confluence is switched on in Settings, and a wiki that limits how
  many calls it takes in a stretch of time
- When: the user publishes a feature, or a folder of them, to the wiki
- Then: every call the publish makes to the wiki — the parent lookup, the
  page, its attachments — waits until the pause has passed since the last
  one ended, so the calls of a folder's run are spread out rather than sent
  as fast as the wiki answers
- and the pause carries from one feature of a folder's run to the next: the
  first call for a feature waits out the last call for the one before
- and a call waits only for what is left of the pause: the first call to a
  wiki, or one made after the pause has passed on its own, is sent at once
- and paced calls to one wiki go one at a time
- and the pause is 1.5 seconds until it is changed in Settings → Confluence,
  "Pause between calls (seconds)": a number from 0 to 60, a fraction
  allowed, saved when the field is left; 0 is no pause, and a field left
  empty or holding no number keeps the pause it had
- and the server refuses a pause that is no number from 0 to 60
- and a pause in the settings file that is no number from 0 to 60 — edited
  there by hand, say — counts as the 1.5 second default
- and only publishing is paced: importing from Confluence, the agent's
  reads of the wiki and the check of a new token are sent as before, and
  publishing to a file asks nothing of the wiki
- and the settings file view shows it under Integrations, in seconds, and 0
  as Off

[test: the pause is 1.5 seconds until it is set, and takes a fraction or 0 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1112 ]
[test: a pause that is no number from 0 to 60 seconds is refused and the last one kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1122 ]
[test: a call waits what is left of the pause since the last one ended, and never longer than the pause : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1132 ]
[test: each call of a publish after the first waits out the pause : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1143 ]
[test: paced calls to one wiki go one at a time, and a pause of 0 or a call outside a publish waits for nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1181 ]
[test: a folder's publishes keep the pause set in Settings between every call to the wiki : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1191 ]
[test: a number field holding the pause in seconds, from 0 to 60 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L298 ]
[test: what is typed is saved as seconds within the range, and an empty or unusable field keeps the pause : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L305 ]
[test: the pause between calls to Confluence reads in seconds, and 0 as Off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L55 ]
[test: a pause in the settings file that is no number from 0 to 60 counts as the default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1208 ]

## S21: The page's layout is a template, edited in Settings @v1 [proposed]

- Given: Confluence is switched on in Settings, and a data repo is open
- When: the user opens Settings → Confluence, "Page template"
- Then: a field shows the template the repo's pages are laid out by —
  Confluence's storage format with placeholders the app fills in — which is
  the app's built-in one until the repo keeps its own, with "Save template"
  and "Reset to default" under it and the list of placeholders it may use
- and a saved template is kept in the data repo, in
  `.specdriven/confluence-page-template.xhtml`, committed and pushed like
  the rest of the repo, so everyone publishing from it gets the same page;
  saving the built-in template, or an empty field, takes that file away and
  the repo follows the app's again
- and every page published from the repo is laid out by it: one sent to the
  wiki, one saved as a file, each file of a folder's zip
- and with the built-in template the page is what it was before there was a
  template to change (S8)
- and `{{name}}` is filled in with a value, `{{#name}} … {{/name}}`
  repeats for each item of a list or shows once when a value is not empty,
  and `{{^name}} … {{/name}}` shows when it is empty; a name is looked up
  innermost first — a scenario's, then its group's, then the page's
- and the page offers `jira`, `feature`, `description`, `scenarios`,
  `noScenarios` and `groups`; a group offers `polarity`,
  `polarityColour` and its own `scenarios`; a scenario offers `number`,
  `name`, `body`, `status`, `version`, `hasTests` and `tests`,
  each of which offers `test`
- and `groups` holds the scenarios as one group that names no polarity,
  or — with "Positive and negative scenarios" on — a Positive group and a
  Negative one, one with no scenario in scope left out
- and a line break in the template, with the spaces and tabs around it, is
  layout and is left out of the page; a CDATA section is kept as written,
  and nothing in it is a placeholder
- and everything from the feature arrives escaped, or as markup the app
  rendered, whatever the template: there is no placeholder that lets a
  feature's text through as markup, and a placeholder written in a feature
  is the feature's text
- and a template is checked as it is typed and again by the server, and one
  with a problem is not saved, the problem shown with its line: a name that
  is no placeholder, a section left open or closed out of turn, a
  placeholder outside the section that gives it, markup that does not
  close or a section that does not hold whole tags, a bare `<` or `&`,
  a placeholder that holds markup written inside a tag, an attachment of
  the template's own, or more than 50,000 characters
- and a template file with a problem — edited by hand, say — is shown in
  Settings with what is wrong, and refuses every publish from the repo
  before anything is sent to the wiki, saying so, until it is fixed or reset
- and a macro the template writes — a table of contents, a panel — is left
  out of a page saved as a file, what a panel holds kept
- and the template's routes refuse while Confluence is switched off, and in
  the hosted app
- and in a data repo the user cannot write the template is shown without
  "Save template" or "Reset to default"

[test: the page follows the template, which may show a status and leave the tests out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L257 ]
[test: the scenarios come grouped by polarity only where the template asks for the groups : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L291 ]
[test: whatever the template, what comes from the feature is escaped, in text and in an attribute : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L307 ]
[test: a value is filled in as given, and one the view has nothing for is left out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L18 ]
[test: a section repeats for each item of a list, and looks a name up innermost first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L23 ]
[test: a section on a value shows once when it is not empty, and an inverted one when it is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L34 ]
[test: line breaks and the indentation around them are layout, left out of the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L44 ]
[test: a CDATA section is kept as written, and nothing in it is a placeholder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L49 ]
[test: a value's own line breaks and braces are kept, never read as template : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L55 ]
[test: passes its own check, and every placeholder it uses is listed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L61 ]
[test: nothing, or the built-in text however its lines end, is the built-in template : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L67 ]
[test: a placeholder the app does not know is refused, with its line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L79 ]
[test: a section left open, or closed out of turn, is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L85 ]
[test: a placeholder outside the section that gives it is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L96 ]
[test: markup that does not close is refused, with the line of the tag : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L107 ]
[test: a bare < or & is refused, in text and in an attribute : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L118 ]
[test: a section must hold whole tags : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L126 ]
[test: a placeholder that holds markup cannot sit inside a tag, one that holds text can : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L137 ]
[test: an attachment of the template's own is refused, an image by url is not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L144 ]
[test: a Confluence macro of the template's own passes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L151 ]
[test: a template longer than fits is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplate.test.ts#L159 ]
[test: the template lives in the data repo's .specdriven folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L32 ]
[test: with no file, or an empty one, the data repo follows the built-in template : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L36 ]
[test: a template of the repo's own is written tidied, into a folder made for it, and read back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L45 ]
[test: writing the built-in template removes the repo's own file, and a missing one is no error : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L53 ]
[test: a template with a problem is never written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L60 ]
[test: a file edited by hand into a problem reads with it, and is no template to publish with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateFile.test.ts#L66 ]
[test: a data repo with no template of its own publishes with the built-in one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1251 ]
[test: a saved template is kept in the data repo, and answered from then on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1258 ]
[test: a template with a problem is refused and the one before it kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1266 ]
[test: saving the built-in template, or none, takes the data repo's own away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1276 ]
[test: the template is refused while Confluence is off, and in the hosted app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1286 ]
[test: a page sent to the wiki is laid out by the data repo's template : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1297 ]
[test: a page saved as a file follows the template, with none of its macros left : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1309 ]
[test: a template file with a problem refuses a publish, to the wiki or to a file, before anything is sent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluencePublish.test.ts#L1319 ]
[test: a macro the page's template wrote is taken out, what a panel holds kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceFile.test.ts#L71 ]
[test: the built-in template in a field, with nothing to save or reset yet : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L326 ]
[test: a data folder's own template says where it is kept, and can be reset : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L335 ]
[test: a template with a problem shows it in place of the note, and cannot be saved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L342 ]
[test: a folder the user cannot write shows the template without Save or Reset : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L349 ]
[test: every placeholder is listed with what it holds and where it goes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L356 ]
[test: Save has something to save only for a changed template with no problem, and Reset only away from the built-in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceDialogs.test.tsx#L364 ]
[test: a page offers its template every placeholder Settings lists, each where it says, and no other : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceStorage.test.ts#L275 ]
[test: the row reads the data folder's template, with what is wrong with it when something is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateSetting.test.tsx#L29 ]
[test: there is no template to show with no data folder open, Confluence off, or no server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateSetting.test.tsx#L42 ]
[test: saving sends what was typed and answers the template the folder now publishes with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateSetting.test.tsx#L55 ]
[test: a save the server refuses is said in its words, and one that never arrives says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/confluenceTemplateSetting.test.tsx#L62 ]
