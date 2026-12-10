# Tokenless proxy

Some sites, a company portal behind single sign-on say, can only be called
by a browser a person signed in with. The Tokenless proxy plugin, installed
from the marketplace (app/plugins.feature.md), lets a script call such a
site without holding a token: a session is a browser with a profile of its
own and a local port beside it. The user signs in once in the browser's
window; after that, whatever url follows the port is called with that
browser's cookies.

    curl http://localhost:8889/https://portal.example.com/api/some-endpoint

Several sessions can be open at once, each isolated from the others. The
browser is the Chrome already on the computer, driven by Playwright, whose
HTTP calls share the browser context's cookies.

Limits: only cookies travel, so a site that keeps its sign-in as a token in
the page's memory does not work; answers are held in memory, with no
streaming and no WebSockets.

## S1: Create a browser session @v1 [proposed]

- Given: the Tokenless proxy plugin is installed and its tab is open
- When: the user presses "New session" and gives it a name
- Then: the session is listed with a port of its own: 8888 for the first,
  then 8889 and so on, skipping a port another session holds or another
  program listens on
- and it is kept on this computer only, under the app's home
  (`~/.specdriven/tokenless-proxy`), never in a data repository
- and a name that is empty, longer than 60 characters or already taken is
  refused with a message

[test: a new session gets the first port from 8888 that is free : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/store.test.ts#L47 ]
[test: a port another program listens on is not free : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/store.test.ts#L70 ]
[test: a new session needs a name of its own; its hosts are kept as bare names : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/store.test.ts#L81 ]
[test: the sessions are kept under the settings home, never in a data folder : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/store.test.ts#L32 ]

## S2: Open a session's browser @v1 [proposed]

- Given: a session that is closed
- When: the user presses "Open browser"
- Then: the Google Chrome installed on the computer starts on the session's
  own profile folder, or Microsoft Edge when there is no Chrome
- and it opens on the session's start page when one is set, so the user can
  sign in to the site there
- and the session's port starts forwarding, and the session reads "Open"
- and no browser is downloaded

[test: an open session forwards on its port; a closed one does not : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L30 ]
[test: a session is made, opened, called through, closed and deleted over the routes : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/routes.test.ts#L46 ]
[test: the installed Chrome is started on the session's profile, with a window and its sign-ins kept : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L107 ]
[test: the browser opens on the start page, unless it brought pages back from last time : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L145 ]
[test: with no Chrome, Edge is started; with neither, the session is told what to install : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L125 ]

## S3: Call a site through a session's port @v1 [proposed]

- Given: a session is open and its browser is signed in to a site
- When: a script calls the port with the site's whole url after it, such as
  `curl http://localhost:8889/https://portal.example.com/api/some-endpoint`
- Then: the site is called with that browser's cookies, and the script gets
  the site's answer: its status, headers and body
- and the method, the body, the query and the script's own headers are
  passed on; the User-Agent is the browser's
- and the script never holds a token: `Set-Cookie` is taken out of every
  answer, so the cookies stay in the browser
- and a request that names no url is answered with 400 and a line showing
  how to call the port
- and an answer the proxy made itself, not the site, carries the header
  `X-Tokenless-Proxy-Error`

[test: a call through a session's port carries that browser's sign-in, and only that browser's : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/live.test.ts#L61 ]
[test: the url after the port is called through the browser, query and all : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L57 ]
[test: the method, the body and the caller's headers go to the site; the connection's own do not : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L125 ]
[test: the site's cookies stay in the browser, and the body's length is the decoded one : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L161 ]
[test: a url whose two slashes a client folded into one is still read : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L70 ]
[test: a request that names no url is told how to call the port : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L80 ]
[test: a call the browser cannot make is the proxy's error, not the site's : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L237 ]
[test: the port answers on this computer, as curl calls it : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L258 ]
[test: a call is made with the browser's cookies, without following redirects : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L161 ]

## S4: Sessions are isolated from each other @v1 [proposed]

- Given: two sessions are open, and the user signed in to a site in the
  first only
- When: the same url is called through each session's port
- Then: the call through the first port is answered as the signed-in user,
  and the call through the second is not
- and each session has its own port, its own profile folder and its own
  browser; closing one leaves the other forwarding

[test: each session has its own port, its own profile and its own browser : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L70 ]

## S5: Only a session's allowed hosts are called @v1 [proposed]

- Given: a session lists the hosts it may call, one per line
- When: a call through its port names a url on another host
- Then: the call is refused with 403 and the site is not contacted
- and `portal.example.com` allows that host, `*.example.com` every subdomain
  but not `example.com` itself, and `localhost:3000` that port only
- and a pasted url is kept as its host
- and a session with no hosts yet refuses every call and says so

[test: only the session's allowed hosts are called : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L89 ]
[test: a host is kept as a bare name, whatever was pasted : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L112 ]

## S6: Requests from a web page are refused @v1 [proposed]

- Given: a session is open
- When: a page in any browser sends a request to the session's port
- Then: it is refused with 403 before its url is read, because a page could
  otherwise act as the user on the sites the session is signed in to
- and a request is taken to come from a page when it carries the `Origin` or
  `Sec-Fetch-Site` header a browser adds, or when its `Host` is not the
  port's own name on this computer
- and a script is not a page: curl, and the fetch of Node or Bun, are
  answered
- and the port listens on this computer only

[test: a request a web page sent is refused before its url is read : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L209 ]

## S7: A redirect comes back to the caller @v1 [proposed]

- Given: the site answers a call with a redirect
- When: the redirect's target is on one of the session's allowed hosts
- Then: the caller gets the redirect with its `Location` pointing through
  the port, so a caller that follows redirects keeps the browser's cookies
- and a redirect to any other host is returned as the site wrote it and is
  not followed: a sign-in page there means the session has expired

[test: a redirect to an allowed host comes back through the port; any other is left as the site wrote it : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/proxy.test.ts#L193 ]

## S8: Close a session and keep its sign-in @v1 [proposed]

- Given: a session is open
- When: the user presses "Close browser", or closes the browser window
- Then: the browser ends and the port stops answering
- and the profile is kept, so the next open is still signed in, session
  cookies included
- and switching the plugin off closes every browser and every port, and
  keeps the sessions

[test: closing the browser window closes the port : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L60 ]
[test: the last window closing is the browser closing, though Chrome may keep running : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L186 ]
[test: closing a session while its browser starts leaves nothing running : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L160 ]
[test: the plugin going closes every browser and every port, and keeps the sessions : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L189 ]
[test: switching the plugin off closes every browser and port, and its routes are gone : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/routes.test.ts#L93 ]

## S9: Edit a session @v1 [proposed]

- Given: a session is selected in the tab
- When: the user changes its name, allowed hosts or start page and saves
- Then: the change is kept, and applies to an open session at once
- and the port can be changed only while the browser is closed
- and a port that belongs to another session, or is outside 1024 to 65535,
  is refused with a message

[test: an edit applies to an open session at once, except its port : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L96 ]
[test: an edit changes what it names and keeps the rest, the id above all : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/store.test.ts#L114 ]
[test: a mistake is answered in words, with the status it deserves : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/routes.test.ts#L71 ]

## S10: Delete a session @v1 [proposed]

- Given: a session is selected in the tab
- When: the user presses "Delete session" and confirms
- Then: its browser is closed, and the session and its profile folder are
  removed from this computer, its sign-in with them
- and its port is free for the next session

[test: deleting a session closes it and removes its profile folder : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L173 ]

## S11: The first open downloads playwright-core @v1 [proposed]

- Given: no session was ever opened on this computer
- When: the user opens a session
- Then: the plugin downloads the one version of playwright-core it names
  from the npm registry, once, into the app's home, and the session reads
  "Setting up (first time only)…" meanwhile
- and the download is used only when its checksum is the one written in the
  plugin; otherwise it is refused and nothing of it is kept
- and a playwright-core folder the user names, by the
  `TOKENLESS_PROXY_PLAYWRIGHT` variable or the plugin's `playwrightPath`
  setting, is used as it is, with no download
- and a registry that cannot be reached is said on the session, with what to
  do instead

[test: the first use downloads the package once, into the settings home : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L94 ]
[test: two sessions opened at once share one download : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L113 ]
[test: a download that is not the expected file is not used, and nothing of it is kept : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L119 ]
[test: an archive that names a file outside its folder is refused whole : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L132 ]
[test: a folder the person names is used as it is, with no download : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L140 ]
[test: a registry that cannot be reached says what to do instead : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L126 ]
[test: the pinned package is the one the plugin's lockfile names : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/runtime.test.ts#L87 ]
[test: while playwright-core is fetched the session says it is setting up : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L143 ]

## S12: A session that cannot open says why @v1 [proposed]

- Given: a session is closed
- When: the user opens it and its port is held by another program, or
  neither Chrome nor Edge is installed
- Then: the session reads "Could not open" with the reason, and nothing is
  left running: no browser, and the port let go
- and a port that is taken fails the open before any browser window appears
- and the next open starts clean

[test: a browser that will not start is said on the session, and its port let go : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L113 ]
[test: a port another program holds fails the open before any browser starts : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/sessions.test.ts#L127 ]
[test: a browser that fails for another reason says so in one line, and Edge is not tried : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/browser.test.ts#L137 ]

## S13: The Tokenless proxy tab @v1 [proposed]

- Given: the plugin is on
- When: the user opens the Tokenless proxy tab
- Then: the sidebar lists the sessions, each with its state and its port,
  and the pane shows the selected one: its state, its fields and the command
  line that calls through its port, with a button to copy it
- and with no session yet the pane says what the plugin is for and offers
  "New session"
- and "New browser session" is a command in the palette
- and the demo and the hosted app have no such tab and no sessions, since
  the browser would be the server's, not the user's

[test: the tab opens its first session, its welcome while there is none : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/client.test.ts#L34 ]
[test: a session's url is its id under the tab's path : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/client.test.ts#L17 ]
[test: the command line names the session's port and its first plain host : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/client.test.ts#L26 ]
[test: the demo has no Tokenless proxy tab : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/client.test.ts#L68 ]
[test: a hosted or demo app offers no sessions, since the browser would be the server's : https://github.com/SpecDriven/plugins/blob/main/plugins/tokenless-proxy/test/routes.test.ts#L109 ]
