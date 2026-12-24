# Plugins and Marketplace

**Assigned:** David

**Created by:** vydra

**Updated by:** vydra

SpecDriven is a small core plus plugins, in the style of DeepSeek Harness:
everything a module adds — a sidebar tab, a pane, routes, shortcuts,
palette commands, a settings section, a sync hook, a document type — is
registered by a plugin through a kernel, and every registration is
reversible, so switching a module off unwinds it without a restart. The
design is on the roadmap (roadmap/plugin-architecture.md); this feature
says what a user sees.

A plugin is a package with two halves: a host half that runs inside the
server (or the desktop app's main process) and a browser half that the
server serves to the app. Plugins are trusted code running in process,
which is what lets them share the app's React, design tokens, command
palette and shortcuts. The first plugins are the app's own modules —
Specs, Notebook and Project — built in and
loaded through the same contract a third party's plugin would use. Further
plugins load from folders on this machine or from a marketplace, a git
repository holding an index. Which plugins are on, and in what order, is
the profile. Each data folder has its own, kept in
`.specdriven/settings.yaml` on this machine like the module switches it
replaces.

## Releases

A plugin in the marketplace is released in versions. Beside its source in
the marketplace repository, a `release` folder holds one zip per version
and `releases.json`, which lists them with their checksums and what each
needs of the app. The app installs from those zips, so any version in the
folder can be installed and an older one put back. A release is cut with
`specdriven plugin release` and published by merging it into the
marketplace's `main`. A plugin with no `release` folder is installed as
its folder is.

## References

- DeepSeek Harness: <https://github.com/deepseek-ai/deepseek-harness> —
  `docs/architecture.md`, `docs/cordis-primer.md`,
  `docs/subsystems/client-modules.md` (the `dsh.client` declaration, boot
  graph and bundle route) and `docs/user/develop/basic/publish.md`
  (`dsh plugin --profile <p> add <path | git | npm>`)
- Cordis: <https://github.com/cordiverse/cordis>
- Overviews: <https://www.datacamp.com/blog/what-is-deepseek-harness>,
  <https://thenewstack.io/deepseek-harness-open-source-plugins/>

## S1: A built-in module is a plugin like any other @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the app starts
- When: the user opens the Plugins page
- Then: Notebook and Project are listed as
  built-in plugins, each with its switch, its version and a line saying
  what it adds
- and the tab rail, the shortcuts, the palette groups and the `/api/<module>`
  routes come from the list of mounted plugins — nothing in the core names
  a module, so a built-in and a third-party plugin are told apart only by
  where they were loaded from
- and a built-in plugin can be switched off but never uninstalled

[test: the browser loader registers the tab while the server says it is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L209 ]
[test: the notebook's switch mounts the plugin's routes and unmounts them again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L36 ]
[test: each special folder's plugin mounts its own routes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L403 ]

## S2: A plugin from the marketplace is installed with consent @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a marketplace is configured on the Plugins page
- When: the user picks a plugin from the marketplace list and presses
  Install
- Then: the app shows the plugin's name, version, description, the
  permissions its manifest declares and a note that it runs with the app's
  own rights, and installs nothing until the user confirms
- and on confirmation the plugin is cloned pinned to the ref the index
  names, into `~/.specdriven/plugins/<id>`, its manifest is read, its
  `api` and `minAppVersion` are checked against this app, and it is added
  to the profile; its tab appears at once, without a restart
- and a plugin whose `api` major the app does not speak, or that needs a
  newer app, is refused with the reason and nothing is left behind
- and Update fetches the ref the index now names and remounts the plugin;
  Remove switches it off, unwinds it and deletes its folder
- and a plugin the marketplace releases in versions is unpacked from the
  zip of one version instead of cloned or copied: the newest this app can
  run, or the one picked
- and Reinstall — or Install of a plugin whose id is installed already,
  from this marketplace or from one that was removed and added back under
  another name — shows the same consent, naming what it replaces, and on
  confirmation swaps a fresh copy at the ref the index names in for the
  installed folder, the plugin on as before
- and in the hosted demo none of this is offered: it installs the plugins
  it shows from the SpecDriven marketplace itself when it starts, the Event
  Models not among them, and a visitor browses the marketplace, those
  plugins marked installed, with no Install, Update, Remove or Refresh

[test: a subdirectory plugin is staged and described first, and installed only on confirmation : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L344 ]
[test: a plugin is reinstalled from a marketplace that was removed and added back under another name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L395 ]
[test: a git-url plugin is installed pinned to the ref the index names, updated to the ref it names now, and removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L470 ]
[test: Remove deletes the whole folder while another process is still deleting files in it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L521 ]
[test: a plugin the app cannot run is refused with the reason and nothing is left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L429 ]
[test: the hosted demo browses the marketplaces, never refreshed, and changes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L717 ]
[test: the hosted demo installs its plugins from the marketplace at start, and not the Event Models : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L745 ]

## S3: A plugin is scaffolded, built and linked from the command line @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the `specdriven` command (the binary, or `bun src/index.ts` in the
  checkout)
- When: the developer runs `specdriven plugin new <id> [dir]`
- Then: a folder with a package.json whose `specdriven` section names the
  id, the `api` version, both halves' sources and the url prefix, a host
  half that registers a route and a browser half that registers a tab, is
  written — and nothing needs installing to build it
- and `specdriven plugin build [dir]` bundles `src/` into `dist/host.js` and
  `dist/client.js`, the browser half over the app's own React, so the
  desktop app can load it
- and the plugin's own code and its libraries get that same React, whichever
  way they import or require it
- and `specdriven plugin link <dir>` adds the folder to this machine's
  profile sources, from where the app finds it like any other folder
- and a bad id, a folder already in use or an unknown command are refused
  with the reason

[test: plugin new, build and link take a plugin from nothing to a mounted tab : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginCli.test.ts#L56 ]
[test: plugin new refuses a bad id or a folder in use, and an unknown command shows the usage : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginCli.test.ts#L98 ]
[test: a browser half that takes React's default export loads over the app's React : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginClientBuild.test.tsx#L58 ]
[test: a browser half's libraries share the app's React, one that requires it and one that imports it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginClientBuild.test.tsx#L71 ]

## S4: A plugin loads from a local folder @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a plugin folder exists — under `~/.specdriven/plugins/<id>`, under
  the data repo's `.specdriven/plugins/<id>`, or at a path named in the
  profile's sources
- When: the app starts, or the folder is added while it runs
- Then: the plugin's host half is mounted and its browser half is served
  to the app, and its tab, shortcuts and commands appear
- and a plugin under the data repo asks for trust once before its first
  load, since the repo is pulled from GitHub
- and a plugin written in TypeScript is built by the app itself when the
  server runs on Bun; the desktop app, whose main process runs on node,
  loads a prebuilt `dist/` only and shows "build this plugin with
  `specdriven plugin build`" when there is none
- and while a path source is being edited the app rebuilds and remounts
  that one plugin, and the browser picks up the new build without a reload
- and a plugin that fails to load fails alone: the others keep running and
  the Plugins page shows the error beside its name

[test: a plugin folder under ~/.specdriven/plugins is found, built, mounted and served : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L114 ]
[test: an edit rebuilds the plugin under a new revision and remounts it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L176 ]
[test: a plugin whose folder goes away is unwound and reported : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L266 ]
[test: a manifest the app cannot accept is refused with the reason, and loads nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L281 ]
[test: a plugin under the data repo asks for trust before its first load : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L324 ]
[test: a plugin that fails to load fails alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L354 ]
[test: a runtime that cannot build loads dist/ only, and refuses a bundle with its own React : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L367 ]
[test: the browser loader imports a served bundle and remounts it at a new revision : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L405 ]

## S5: Each data folder keeps its own plugins @v1 [proposed]

- Given: two data folders on this machine, one showing Roadmap and Tests
  and the other Specs alone
- When: the user switches from one to the other
- Then: the plugins, their tabs and their routes switch with the folder,
  and Settings → Plugins shows the open folder's switches
- and each folder's list is kept under `plugins.repos[<folder>].enabled` in
  `.specdriven/settings.yaml` on this machine, so it stays device-local: it
  does not follow the data repo to another machine or another clone
- and a folder opened for the first time gets its list from the data it
  holds ("A folder's plugins are picked from its data the first time it
  opens"); one with nothing in it shows Specs alone
- and a settings file from before per-folder lists — one device-wide
  `plugins.enabled`, or the old module switches — has that list copied to
  every folder the file already knows, the open one and the recent ones,
  which keep showing what they showed; a folder picked later starts with
  Specs alone
- and an older file that names a folder but holds no list and none of the
  old switches — someone who never changed a plugin — gives the folders it
  knows the default plugins, the Notebook, as that user saw before; a file
  this app has recorded a folder in is never taken for such an older one
- and a plugin found for the first time goes on in the open folder only;
  the other folders list it, switched off
- and a plugin with no tab that switches itself on — Import specs
  (jira-wiki-import.feature.md "The import is a plugin that switches itself
  on"), and Excalidraw (editor/excalidraw-support.feature.md), each once it is installed — is on beside "Specs alone" in every folder, a new one included,
  until it is switched off in that folder, where it then stays off
- and an installed plugin that switches itself on stays off the same way: the first switch-off holds across a restart
- and uninstalling a plugin takes it off every folder's list

[test: each data folder keeps its own plugins, and a new one shows Specs alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L117 ]
[test: a fresh install shows Specs alone without a settings write : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L103 ]
[test: an older device-wide list carries over to the folder that is open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L166 ]
[test: each data folder keeps its own profile; a new one shows Specs alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L237 ]
[test: an older device-wide list is copied to the folders the file knows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L263 ]
[test: an older file with a folder but no plugin list keeps the Notebook on in that folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L188 ]
[test: a self-enabling plugin an older file's list carried over stays off once switched off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L205 ]
[test: an installed self-enabling plugin stays off once switched off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L236 ]
[test: a folder picked in this app still shows Specs alone after a restart : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L273 ]
[test: an older file with folders but no list gives them the defaults; one with repos does not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L308 ]

## S6: Plugin urls serve the app shell @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a plugin is on and has registered a url prefix, `/tests` say
- When: the user opens `/tests/…` from the address bar, a link, or as
  `specdriven://tests/…` from another app
- Then: the app shell is served and the plugin's view opens with the
  sidebar on its tab, the way `/notebook/<entry>` opens an entry
  (engineering-notebook.feature.md "Deep links")
- and with the plugin off the url goes home, and a url no plugin claims
  shows the not-found page

[test: the plugin's urls serve the app shell whether it is on or off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L189 ]

## S7: The marketplace is a git repository with an index @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Plugins page names one or more marketplaces, each a git url
- When: the user opens the marketplace list, or presses Refresh
- Then: each marketplace is cloned by the first way that works, or pulled
  through the app's own git engine, into `~/.specdriven/marketplaces/<name>`,
  so it works with `gh`, the app's sign-in or the bundled JavaScript git
  alike, and its `marketplace.json` is read
- and the index names the marketplace and its owner and lists plugins,
  each with a name, a description, a version, a category, tags and a
  source — a git url with a ref, or a subdirectory of the marketplace itself
- and the list shows every plugin with those fields, marks the ones
  already installed and offers Install, Update or Remove accordingly
- and a plugin kept in a subdirectory with a `release` folder is listed
  with the versions that folder holds, on a version chip beside its
  actions
- and an index that does not parse is reported beside the marketplace's
  name and does not hide the other marketplaces
- and the SpecDriven marketplace is always among them, whatever the
  settings name; any other can be added and removed

[test: each marketplace is cloned through the git engine and its index listed; a broken one is reported on its own row : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L255 ]
[test: marketplace.json is read as an index, and refused when it is not one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L187 ]
[test: Browse reads the cache, and Refresh afterwards pulls : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L126 ]
[test: the settings carry the marketplaces, and GET /api/state lists them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L573 ]

## S8: The profile lists enabled plugins in tab order @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: `.specdriven/settings.yaml` on this machine holds an ordered
  `enabled` list for the open data folder, under `plugins.repos[<folder>]`
  ("Each data folder keeps its own plugins")
- When: the app starts
- Then: exactly the listed plugins are mounted, in that order, and the
  sidebar shows their tabs in that order, Specs among them ("Specs is a
  built-in plugin")
- and a settings file from before plugins, with the `roadmap`, `tasks`,
  `notebook`, `models`, `testing` and `issues` switches, is read as the
  matching list once and works as it did
- and an id in the list that no source provides is reported on the
  Plugins page and otherwise ignored
- and the hosted demo starts with Specs alone (and Excalidraw, which it
  installs from the marketplace): the other built-in plugins, and qTest, Tests and Roadmap
  it installs from there too, are listed on the
  Plugins page switched off, for a visitor to turn on
- and the list is device-local, like the switches it replaces: it does not
  follow the user to another machine

[test: a settings file from before plugins is read as the matching profile : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L86 ]
[test: the profile's order is the tab order, and an id nothing provides is reported : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L146 ]
[test: a settings file with the old switches is rewritten as the profile on start, and works as it did : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L73 ]
[test: PUT /api/state takes the profile whole, or a legacy switch as an alias : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L289 ]
[test: Specs alone, and every other optional setting on except IntelliJ IDEA : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demo.test.ts#L145 ]
[test: a visitor turns the roadmap on and it lists the dataset's pages : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demo.test.ts#L130 ]

## S9: Turning a plugin off unwinds everything it registered @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a plugin is on and one of its views has the pane
- When: the user switches it off on the Plugins page
- Then: its tab, its shortcuts, its palette commands and its settings
  section disappear, its routes answer 404 — the server refuses the
  module's requests, not just the UI (tests.feature.md) — and its sync hook
  no longer runs on the tick
- and the open view leaves the pane and the app goes home
- and the plugin's data in the data repo is left alone
- and switching it on again mounts it afresh, with its tab, shortcuts and
  routes back, without a restart

[test: the notebook's switch mounts the plugin's routes and unmounts them again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L36 ]
[test: switching a folder plugin off unwinds its routes, and on mounts it again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginSources.test.ts#L217 ]
[test: effects unwind last-in-first-out, and only once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/kernel.test.ts#L21 ]
[test: a plugin waits for its injects and unmounts when one goes away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/kernel.test.ts#L43 ]

## S10: The marketplaces are refreshed on start when external plugins are installed @v1 [proposed]

- Given: the Plugins page names the default SpecDriven marketplace
  (`https://github.com/SpecDriven/plugins`), under whatever name
- When: the app starts
- Then: the default marketplace is pulled once in the background, even
  with only the built-in plugins, so the agent plugins and the update
  check below read its index as it is now
- and when a plugin from outside the app is installed — from a
  marketplace, linked from a folder, or in the data folder's own plugins
  folder — every other marketplace the Plugins page names is pulled too,
  so the marketplace list offers Update for a plugin whose index row moved
  on since the last start, without pressing Refresh
- and the start does not wait for it: the app opens at once, and the agent
  plugins installed for the commands found on this machine
  (agents/agent-plugins.feature.md) read the index once the pull is over
- and a marketplace that cannot be reached keeps the copy it had, is
  logged, and does not hold up the others
- and neither the hosted app, the hosted demo nor the read-only site pulls
  at all

[test: a start pulls the marketplaces when an external plugin is installed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L858 ]
[test: a start leaves the marketplaces alone with the built-ins only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L860 ]
[test: the start's refresh pulls the default marketplace always and the others only when an external plugin is installed, and logs one it cannot reach : https://github.com/SpecDriven/specdriven-app/blob/main/tests/autoInstall.test.ts#L206 ]
[test: the default marketplace is known by its url, whatever its name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L40 ]

## S11: Refresh clones a marketplace afresh when its copy can no longer be pulled @v1 [proposed]

- Given: a marketplace's copy in `~/.specdriven/marketplaces/<name>` can no
  longer be pulled — its upstream history was rewritten ("refusing to merge
  unrelated histories"), or a checkout was left half-done
- When: the user presses Refresh on the Plugins page — offered whether or
  not the marketplace list has been browsed yet
- Then: the copy is thrown away and the marketplace is cloned again by the
  first way that works, its index read and listed, and Refresh pulls again
  from then on
- and there is no separate Re-clone action: Refresh does it when needed
- and the fresh clone takes the old copy's place only once it is whole: a
  remote that cannot be reached is reported beside the marketplace and the
  old copy stays
- and installed plugins are left as they are
- and the hosted demo neither pulls nor clones again; the hosted app pulls
  but never throws a copy away to clone it afresh

[test: Refresh clones a marketplace afresh when its history was rewritten upstream, and one that cannot be reached keeps its copy : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L305 ]
[test: offers Refresh before the list is browsed, and no Re-clone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L108 ]
[test: Refresh before browsing opens the list with a single pulling read : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L116 ]
[test: the hosted demo browses the marketplaces, never refreshed, and changes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L717 ]

## S12: A tab's sidebar uses the section head @v1 [proposed]

- Given: a plugin's tab in the sidebar — Roadmap, Tasks, Notebook, Issues,
  Tests, Fix this app
- When: the user looks at its list
- Then: it opens with the same section head the Specs tree has: the tab's
  name in small capitals (a link to the tab's overview where it has one —
  Tests, Issues), a Filter chip where the list has facets (issue state,
  tasks open or done), and the tab's "new" actions as quiet icon buttons
  with tooltips at the head's right edge — never a row of buttons of its
  own
- And: `c` on the tab creates the tab's own thing — a page, a task, an
  entry, a case, an issue, a fix — and the tab's tooltip in the tab bar
  carries its `g` chord
- And: the list is a keyboard tree like the Specs tree: ↑ ↓ Home End walk
  its rows, Shift+F10 opens the focused row's ⋯ menu, and a row opened from
  elsewhere — a deep link, the command palette — is scrolled into view
- And: clicking the tab only turns the sidebar to the list; the head's
  link and the rows open the pane

[test: `c` makes a feature from home and a scenario on a feature page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L406 ]

## S13: A tab's rows use the sidebar row @v1 [proposed]

- Given: a plugin's tab in the sidebar
- When: the user reads its list
- Then: every row has the shape the Specs tree's rows have — a leading
  glyph, the name, a trailing mark, the ⋯ menu — on the same padding, the
  open row filled as the open feature's is, and what the row carries takes
  a slot rather than a shape of its own: a roadmap page's assignee as an
  avatar at the end, a task's done mark at the start with the name muted
  rather than struck through, an entry's kind as a glyph over a line with
  its author and day, an issue's number at the start, a fix's status as a
  glyph
- And: a plan's progress is the same ring a feature's publish rollup is,
  never a count in text
- And: the tab bar is one row however many tabs there are — the open tab
  shows its name, the others their icon with a tooltip, except in the
  drawer on a small screen, where every tab keeps its name

## S14: Plugins with an update are offered in a dialog at start @v1 [proposed]

- Given: a plugin installed from a marketplace whose index row, after the
  start's refresh, names a newer version than the one installed — or pins
  it to another ref
- When: the app starts
- Then: once the refresh is over a "Plugin updates" dialog lists each such
  plugin with the version installed and the version offered, every one
  ticked
- and Update fetches the ticked plugins one after another the way the
  marketplace list's Update does — their tabs and routes are remounted
  without a restart — showing each one's progress and, beside it, why one
  failed while the others still update
- and Not now closes the dialog and changes nothing; it is offered again at
  the next start, and not again in this run of the app, a reload included
- and a plugin released in versions is offered the newest version this
  app can run, and is not listed while the user holds it at an older one
- and with nothing to update, the marketplace not reachable, a plugin
  linked from a folder or shipped with the data folder, or in the hosted
  app, the hosted demo or the read-only site, no dialog appears

[test: a plugin whose index row is newer, or pinned to another ref, is offered; nothing else is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L65 ]
[test: versions compare part by part, a pre-release before its release : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L31 ]
[test: the start's check reads the installed plugins against the indexes it is handed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L105 ]
[test: a start pulls the marketplaces when an external plugin is installed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L858 ]
[test: lists each plugin ticked, with the version installed and the one offered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdatesDialog.test.tsx#L84 ]
[test: Update runs the ticked plugins in order and closes once all are updated : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdatesDialog.test.tsx#L95 ]
[test: a failure is shown beside its row, the others still update, and Close answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdatesDialog.test.tsx#L107 ]
[test: Not now updates nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdatesDialog.test.tsx#L125 ]
[test: the offer is empty when the server refuses or answers none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdatesDialog.test.tsx#L133 ]

## S15: A plugin repository is cloned by the first way that works @v1 [proposed]

- Given: a marketplace, or a plugin the index names by a git url, is not
  on this computer yet — or Refresh is cloning a marketplace afresh
- When: the app clones it
- Then: it tries the git installed on the computer first, then the git
  built into the app, then the GitHub CLI, moving on to the next when one
  fails, whatever Git access Settings names
- and a way this computer does not have is skipped: no git installed
  leaves the built-in git alone, and the hosted app never uses the GitHub
  CLI
- and what a failed try left behind is removed before the next one starts
- and when every way fails the error names each one with its reason

[test: the system git is tried first, then the built-in git, then the GitHub CLI : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRepoClone.test.ts#L47 ]
[test: a way that fails hands over to the next, which starts from an empty folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRepoClone.test.ts#L71 ]
[test: when every way fails the error names each with its reason, and nothing is left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRepoClone.test.ts#L90 ]
[test: a plugin repository is cloned whichever engine Settings names, and with no git installed at all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRepoClone.test.ts#L106 ]

## S16: A plugin is released as a versioned zip in its release folder @v1 [proposed]

- Given: a plugin's folder in a marketplace repository, its `package.json`
  naming version 1.19.0
- When: its author runs `specdriven plugin release` in the folder
- Then: the plugin is built and `release/<id>-1.19.0.zip` is written beside
  its source, holding what runs — `package.json`, the built halves under
  `dist/` without their source maps, the README and the licence — and none
  of its sources
- and `release/releases.json` lists the version on top with the zip's
  name, its SHA-256, its size, the day, the plugin api it speaks, the
  oldest app it runs in and the note given with `--notes`
- and the same files always give the same zip
- and a version that is in the folder already is refused: a release is
  never written again
- and the newest ten versions are kept unless `--keep` says otherwise; an
  older one's zip and row are dropped
- and committing the folder to the marketplace is what publishes the
  version: the marketplace list then offers every version in it, newest
  first

[test: plugin release adds package.json's version to the release folder as a zip, and never writes one again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginCli.test.ts#L115 ]
[test: plugin release keeps the newest ten versions when --keep does not say otherwise : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginCli.test.ts#L175 ]
[test: a zip unpacks to the files it was written from : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L51 ]
[test: the same files give the same bytes, whatever order they are handed in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L62 ]
[test: the system's unzip reads a zip this app wrote : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L151 ]
[test: this app reads a zip the system's zip wrote, folders and all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L160 ]
[test: a zip is unpacked into a folder, its subfolders made : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L68 ]
[test: the checksum is the one every zip tool computes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L75 ]
[test: releases.json is read newest first, and refused when it is not a list of zips with checksums : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L125 ]
[test: a release is named after its plugin and version, a scope folded into the name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L163 ]
[test: the marketplace lists a plugin's released versions, newest first, with why this app cannot run one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L212 ]

## S17: Any released version of a plugin can be installed @v1 [proposed]

- Given: a marketplace plugin with several versions in its release folder
- When: the user opens the version chip on its row in the marketplace list
- Then: the menu lists every version, newest first, each with its date and
  note, and the installed one is ticked
- and a version this app cannot run — it needs a newer SpecDriven, or
  another plugin api — is greyed with the reason, and a withdrawn version
  is not listed unless it is the one installed
- and before an install the version picked is the one Install names in its
  consent and fetches; untouched, that is the newest this app can run
- and on an installed plugin, picking another version switches to it at
  once: its zip is unpacked in place of the installed folder, and the
  plugin's tab and routes are remounted without a restart
- and Reinstall unpacks the installed version afresh, not the newest
- and a plugin with no release folder has no chip and installs from its
  folder as before

[test: the chip names the newest version this app can run, and its menu the others with why one cannot be picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L211 ]
[test: the version picked is the one Install stages and confirms : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L234 ]
[test: an installed plugin switches to the version picked at once; held, it says so and Update names where it goes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L273 ]
[test: the menu's rows say what each version is; the newest offered passes over what this app cannot run : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L317 ]
[test: a switch asks the server for the version by the plugin's id, a scope encoded : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L342 ]
[test: any released version can be installed, and an older one is held with no update offered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L282 ]

## S18: A plugin rolled back to an older version stays there until the user updates it @v1 [proposed]

- Given: a plugin installed at 1.19.0, with 1.18.0 in its release folder
- When: the user picks 1.18.0 from its version chip
- Then: the plugin runs 1.18.0, its row says it is held, and it remembers
  the version it replaced
- and the start's "Plugin updates" dialog does not offer 1.19.0 while the
  plugin is held
- and the row's Update names where it goes — "Update to v1.19.0" — and
  pressing it moves the plugin there and lets go of the hold
- and the older version is unpacked from the marketplace's copy on this
  computer, so it is put back with no network
- and a plugin on a version that was withdrawn since is offered the newest
  good one at the next start, held or not, and its row offers to move
  there

[test: a plugin rolled back is held at that version and remembers the one it replaced; Update moves it on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L308 ]
[test: a version this machine already has the zip of is put back without the network : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L333 ]
[test: a plugin on a version that was withdrawn is offered the newest good one at start, held or not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L350 ]
[test: a released plugin is offered the newest version this app runs — unless held — and moved off a withdrawn one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L215 ]
[test: an install record keeps the checksum, the version it replaced and the hold : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L202 ]
[test: on the newest version this app runs there is no Update; on a withdrawn one, Move names the way off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L303 ]

## S19: A plugin that fails after an update offers its previous version @v1 [proposed]

- Given: a plugin that was moved from 1.18.0 to 1.19.0 and now fails to
  load
- When: the user opens the Plugins page
- Then: under the plugin's error a "Roll back to v1.18.0" link puts the
  version it replaced back, held there like any version picked by hand
- and the version put back loads at once, without a restart, its tab and
  routes back; so does an update past the version that failed
- and a roll back the app cannot do says why under the plugin
- and a plugin that loads, one that was never on another version, and the
  hosted demo offer no such link
- and a held plugin's row says so beside its version

[test: a version that fails to load is rolled back to the one it replaced, which loads without a restart : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L405 ]
[test: a plugin that fails after a version change offers the version it replaced, and nothing else does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginsPageRollback.test.tsx#L125 ]
[test: a roll back the server refuses says why under the plugin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginsPageRollback.test.tsx#L150 ]
[test: a held plugin says so beside its version, and the hosted demo offers no roll back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginsPageRollback.test.tsx#L162 ]

## S20: A release whose checksum does not match is refused @v1 [proposed]

- Given: a release zip in the marketplace's copy that is not the file
  `releases.json` lists — its SHA-256 differs, it holds another version
  than its row says, or it is not there
- When: the user installs that version, or switches to it
- Then: the app refuses with the reason and nothing is installed: no
  folder is left under `~/.specdriven/plugins`, and a plugin installed
  already keeps running the version it had
- and a zip that carries anything but plain files under its own folder — a
  symlink, an encrypted entry, a path that leaves the folder, more bytes
  than it declares — is refused the same way, before a file is written
- and a `releases.json` the app cannot read is reported on that plugin's
  row, where nothing of it installs, and does not hide the other plugins

[test: a zip that is not what releases.json says is refused and nothing is left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L371 ]
[test: a zip with an entry that leaves the folder is refused and nothing is written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L89 ]
[test: a symlink, an encrypted entry, a zip64 zip and an unknown compression are refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L102 ]
[test: an entry whose bytes are not what it declares is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L123 ]
[test: a zip past the limits, a truncated one and a file that is no zip are refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L138 ]
[test: a zip with more entries than a release could hold is refused by default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L170 ]
[test: a path that would leave the folder is not an entry : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginZip.test.ts#L80 ]

## S21: An app too old for the newest release installs the newest one it can run @v1 [proposed]

- Given: a plugin whose newest release needs a newer SpecDriven than this
  one, with an older release this app can run
- When: the user presses Install or Update, or the app installs an agent's
  plugin on its own
- Then: the newest version this app can run is installed, not the newest
  one listed, and the consent names that version
- and the start's "Plugin updates" dialog offers that version and no newer
  one
- and a pre-release version is never chosen this way: it is installed only
  when picked
- and when no version runs in this app the install is refused with what
  the newest one needs

[test: Install unpacks the newest version this app can run from its zip : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginReleases.test.ts#L257 ]
[test: a release this app cannot run says why; the newest it can run is what Install means : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L181 ]

## S22: An empty repository is initialized as a marketplace @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

A company keeps its own plugins in a marketplace of its own — a private
repository, say — set up from the app rather than by copying the SpecDriven
one by hand.

- Given: a repository the user has created on its git host, empty or
  holding only what the host put there, and no `marketplace.json`
- When: the user chooses Initialize marketplace… in the Marketplaces section
  of the Plugins page and gives its git url
- Then: the app clones it through its git engine, writes a
  `marketplace.json` named after the repository with no plugins, a README
  saying how to add and release plugins and how users add the marketplace,
  a `plugins` folder, and the CI workflow, scripts and `.gitignore` of the
  SpecDriven marketplace as the app's copy of it has them
- and commits them and pushes `main`, which then tracks the remote's
- and only once the push has gone through is the marketplace added to the
  list and the list opened, showing it with no plugins
- and a README or `.gitignore` already in the repository is kept, as are
  its commits
- and a repository that already has a `marketplace.json`, one already on
  the list, one that cannot be cloned and one that refuses the push are
  each refused with the reason, nothing is added and no working copy is
  left behind
- and the hosted demo and a hosted worker offer no such thing

[test: an empty repository is initialized as a marketplace: index, README and CI pushed to main : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L577 ]

[test: a repository with commits keeps them, and its own README : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L673 ]
[test: a repository that is a marketplace already, or cannot be pushed to, is refused with nothing left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L690 ]
[test: a marketplace's owner is read from its url : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L710 ]
[test: the cli engine publishes the first branch of an empty repository : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitEngine.test.ts#L374 ]
[test: a repository that already has a branch gets the commit on that branch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitEngine.test.ts#L398 ]
[test: Initialize posts the url and adds the marketplace once the server has pushed it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L401 ]
[test: a refused initialization is shown and nothing is added : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L413 ]
[test: the hosted demo browses the marketplaces, never refreshed, and changes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L717 ]

## S23: The SpecDriven marketplace cannot be removed @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Marketplaces section of the Plugins page
- When: the user looks for a way to remove the SpecDriven marketplace
  (`https://github.com/SpecDriven/plugins`)
- Then: its row is marked Default and has no Remove; every other
  marketplace's row has one
- and settings that leave it out — an empty list saved by an earlier
  version, or a settings file edited by hand — get it back, first on the
  list; one that lists it under another name keeps that name and place
- and a marketplace that took its name for another url is listed under
  that name with a number after it
- and a plugin installed from it while it had its own name still belongs to
  it when the settings now call it something else: the marketplace list
  shows the plugin as installed, and it is offered its updates as before

[test: a plugin installed while the SpecDriven marketplace had its own name is offered its update under the name it has now : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginUpdates.test.ts#L92 ]
[test: a plugin installed while the marketplace had another name is still shown as installed, with its update : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L260 ]
[test: the settings name the marketplaces, and the SpecDriven index is always among them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L223 ]
[test: the SpecDriven marketplace stays on the list whatever the settings say; the others can go : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplace.test.ts#L584 ]
[test: the SpecDriven marketplace has no Remove; another one does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L394 ]

## S24: Specs is a built-in plugin @v1 [proposed]

- Given: a data folder is open
- When: the user opens the Plugins page
- Then: Specs is listed among the plugins as built in, with a switch like
  Roadmap or the Notebook, and while it is on it is first in the order: it
  has no arrows, and nothing moves above it
- and switching it off takes away the Specs tab, its icon on the rail, the
  `g s` shortcut, the features and scenarios the command palette finds or
  lists under Recent, and the imports into a spec folder; the sidebar
  turns to the first tab still on, and a link to a feature opens home
- and while a feature is open the rail lights Specs, whichever tab the
  sidebar shows, as it lights any tab whose page has the pane
- and the feature files, their routes and the sync are untouched:
  switching Specs off hides the tab, the folder's specs are still synced
- and the tabs stand in the list's order, Specs first while it is on —
  the leftmost tab, even when it is switched on after the others or a
  stored list puts it later; with no tab remembered the first one is shown
- and home is the folder's README.md whether Specs is on or off
- and a list stored before Specs was a plugin, which never names it, is
  read with Specs on and first, as it was then; the first write puts Specs
  into every stored list and marks the file (`plugins.format`), so from
  then on a list without Specs has it switched off
- and with every plugin switched off the sidebar says so and links to the
  Plugins page

[test: Specs is listed first as a built-in plugin, and switching it off holds across a restart : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L333 ]
[test: a list from before Specs was a plugin reads with Specs first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L361 ]
[test: switched on after the notebook, Specs is still the first tab, and its tree is the sidebar when picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L233 ]
[test: Specs, while it is on, is always first in the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/plugins.test.ts#L134 ]
[test: Specs has no arrows and nothing moves above it; the others move : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginsPageRollback.test.tsx#L172 ]
[test: the rail carries the tabs in the list's order, Specs only while it is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L257 ]
[test: with Specs switched off a feature's link opens home : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L271 ]
[test: with every plugin switched off the sidebar says where to switch one on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L282 ]
[test: `g s` on a notebook entry turns the sidebar to the tree and opens the README : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L362 ]
[test: the rail's Specs icon on a notebook entry does the same as `g s` : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L374 ]
[test: the palette finds a feature while Specs is on, and none while it is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L386 ]
[test: switching Specs off with a feature open goes home : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L422 ]
[test: the palette's Recent list offers the feature last opened, and not while Specs is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L492 ]
[test: a Recent entry kept from before Specs was a tab still opens its feature : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L513 ]
[test: the palette offers them only while the Specs tab, which draws the dialogs, is on : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/client.test.tsx#L123 ]
[test: a url that is not a feature's is not the Specs tab's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsRoute.test.ts#L25 ]
[test: a tab with no home view always has its door, and the door is home : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsRoute.test.ts#L29 ]
[test: switched off with a feature open and on again, Specs has let the feature go : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L436 ]
[test: a reload tick shows the open feature as the folder now has it, and nothing of it with Specs off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L572 ]

## S25: A folder's plugins are picked from its data the first time it opens @v1 [proposed]

- Given: a data folder this app has not looked at yet — a new one, or one
  in use since before this rule
- When: the folder is opened
- Then: each built-in plugin with data in the folder is switched on: Specs
  for a feature file under `specs/`, the Notebook for a page in its
  folder
- and Specs is switched off when the folder holds no feature and a plugin
  that is on has data, so a folder of notebook entries opens on the
  Notebook alone, with the folder's README.md in the pane
- and a folder with no data keeps its list — Specs alone, for a new one
- and the plugins that were on stay on, in their order; the ones switched
  on follow them
- and the folder is recorded as looked at
  (`plugins.repos[<folder>].checked`), so this happens once: what is
  switched on or off in Settings → Plugins afterwards holds, whatever
  data arrives later
- and the hosted demo and the read-only site are not looked at: the demo
  starts with Specs alone, the site shows Specs and the Roadmap
- and plugins from the marketplace take no part: only the built-in ones
  are picked by their data

[test: the list is made from the data once, what has data goes on and Specs goes off where another has some : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L380 ]
[test: a folder of notebook entries opens on the Notebook alone, and one with specs too shows both : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L425 ]
[test: a folder used before the check is looked at once, its notebook goes on and its empty Specs off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L529 ]
[test: a rescan while a folder opens for the first time keeps the list picked from its data : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L465 ]
[test: a rescan reads the settings after the sync before it has stored its list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L493 ]
[test: a folder of notebook entries opens on the Notebook alone, with the README in the pane : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L220 ]
[test: a folder with features and notebook entries shows both, Specs first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L248 ]
[test: a folder has Specs data once a feature file lies under its specs folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L410 ]

## S26: Sync waits for the tabs that refresh on the tick @v1 [proposed]

- Given: a data folder is open with several plugins on, and a feature is
  open
- When: the reload tick runs — on its interval, or from the Sync button
- Then: each plugin's tab refreshes what it shows, and the Specs tab reads
  the open feature again unless something on its page is being edited
- and Sync's progress lasts until every tab that asked to be waited for
  has finished; a tab that asks for nothing is not waited for
- and a tab whose refresh fails is logged, and stops neither the other
  tabs nor Sync

[test: settle waits for every listener, in order, and logs the one that fails : https://github.com/SpecDriven/specdriven-app/blob/main/tests/kernel.test.ts#L130 ]

## S27: A plugin adds an action to a feature's ⋯ menu @v1 [proposed]

- Given: a plugin that publishes features elsewhere is on — qTest, say
  (external-links/qtest-test-cases.feature.md)
- When: a feature is open and the user opens its ⋯ menu
- Then: the plugin's items follow the core's, in the plugin's order, each
  offered only where the plugin says — qTest's not in the demo or the
  hosted app
- and an item may open a dialog of the plugin's own, shown beside the Specs
  tab's dialogs whatever the pane shows; what it writes into the feature
  shows on the open page as saved
- and while such a dialog is open the single-key shortcuts stay quiet and
  ESC closes it, as with the app's own dialogs
- and switching the plugin off takes its items, its dialogs and its
  Settings section away

[test: puts its items in a feature's ⋯ menu, its dialog beside the Specs tab's and its Settings section : https://github.com/SpecDriven/plugins/blob/main/plugins/qtest/test/qtestPlugin.test.tsx#L57 ]
[test: offers nothing in the demo or the hosted app, and Wiki & qTest only while Confluence is on : https://github.com/SpecDriven/plugins/blob/main/plugins/qtest/test/qtestPlugin.test.tsx#L75 ]
[test: come with the plugin, in order, offered as `when` says, and go with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureActions.test.tsx#L70 ]
[test: say they are open while they show, and ESC closes the one opened last : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureActions.test.tsx#L120 ]

## S28: A plugin keeps tokens per site on this device @v1 [proposed]

- Given: a plugin that talks to a site with a token of the user's — qTest,
  say
- When: the user saves a token in the plugin's Settings section
- Then: it is kept the way the app keeps its own Aha! tokens: one per site, on this device only — an owner-only file named
  after the plugin's kind of site, or the OS key store in the desktop app
- and never in settings.yaml or the data repo
- and a token saved when the integration was built into the app is the
  same file, so it still counts

[test: a kind with no backend of its own is kept by the factory's, until one is handed to it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/siteTokens.test.ts#L241 ]
[test: a plugin's kind is kept by the desktop's factory, named after the kind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/siteTokens.test.ts#L98 ]

## S29: A plugin reads a kind of source for the import @v1 [proposed]

- Given: a plugin that reads one kind of source for Import from Jira/Wiki is on — the Jira plugin, which reads Jira issues (jira-integration/jira-plugin.feature.md), or the Confluence plugin, which reads wiki pages (external-links/confluence-wiki.feature.md)
- When: the import is given a url of that kind
- Then: the Import specs plugin, which decides what kind a url is, asks the plugin to read it and gets back the url to show, a title and the text as markdown
- and a reader may also give its kind a label and say which urls it claims (a site and a key), so a later plugin can add a kind of source the import does not know by name; the Jira and Confluence readers need neither
- and the dialog checks the url's site against the sites the plugin says it holds a token for, before anything is sent
- and what the plugin refuses stops the import with one sentence naming the url
- and the folder's ⋯ menu offers the import for that kind only while a plugin that reads it is on for the open folder; with several folders open, each follows its own plugins
- and with no such plugin on, the import answers a url of that kind by saying the plugin is off

[test: a reader is found by its kind until it is taken away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/importReaders.test.ts#L15 ]
[test: a plugin's reader answers only where the plugin is on; the app's own always does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/importReaders.test.ts#L29 ]
[test: the first reader added for a kind is the one asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/importReaders.test.ts#L48 ]
[test: a reader's long text is cut, its site is checked first, and no reader means Jira is off : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L329 ]
[test: the sites an import can read from are the readers' : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L353 ]
[test: each kind while a plugin reads it, and no longer than that : https://github.com/SpecDriven/specdriven-app/blob/main/tests/importKinds.test.ts#L48 ]
[test: a kind a plugin reads is on while the state names it : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importPlan.test.ts#L35 ]
[test: are what the server names by kind, and none when it refuses or is away : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importDialog.test.tsx#L297 ]
[test: names the wikis with a token, and reads a page as markdown : https://github.com/SpecDriven/plugins/blob/main/plugins/confluence/test/confluencePublish.test.ts#L848 ]
[test: a wiki without a token, a page it does not have and a url that is no page say so with the status to answer : https://github.com/SpecDriven/plugins/blob/main/plugins/confluence/test/confluencePublish.test.ts#L860 ]

## S30: A plugin adds an action to a folder's ⋯ menu @v1 [proposed]

- Given: a plugin that works on a folder of features is on — Confluence, which publishes them (external-links/confluence-wiki.feature.md "Publish a folder's features to Confluence")
- When: the user opens a folder's ⋯ menu in the Specs tree
- Then: the plugin's items stand before Delete, in the plugin's order, each offered only where the plugin says
- and an item is given the folder and every feature under it, its subfolders' included, in the tree's order
- and switching the plugin off takes its items away

[test: a plugin's folder actions come with it, in order, offered as `when` says, and go with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/folderActions.test.ts#L54 ]
[test: a plugin's items in a feature's menu and a folder's open its dialog, the folder's with every feature under it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMenus.test.tsx#L206 ]
[test: with no such plugin, neither menu has the item : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMenus.test.tsx#L226 ]

## S31: A plugin puts a widget in the sidebar @v1 [proposed]

- Given: a plugin with no tab of its own is on — the Pomodoro (pomodoro.feature.md), which times the person's own work
- Then: its parts stand in the shell's own places whatever tab the sidebar shows: an icon in the sidebar's header left of the pane toggles, a panel under the search box, a chip at the foot of the collapsed rail
- and each part is optional, in the plugins' order
- and switching the plugin off takes its parts away

[test: a plugin's widgets come with it, each part in its place and order, and go with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L107 ]
[test: mounted, it puts its parts in the shell, its commands, its clock and its Settings section : https://github.com/SpecDriven/plugins/blob/main/plugins/pomodoro/test/plugin.test.tsx#L57 ]

## S32: A plugin adds a command @v1 [proposed]

- Given: a plugin with no tab of its own is on — the Pomodoro, with `p` and "Stop Pomodoro"
- Then: its keys work like the shell's own single keys, quiet behind a dialog, while typing and while a scenario is edited
- and the command palette lists its commands, each only while the plugin says it applies
- and a command with no key is in the palette and not in the keyboard cheat sheet
- and switching the plugin off takes its keys and commands away

[test: become the shell's shortcuts, a palette-only one kept out of the cheat sheet : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L127 ]
[test: follow the shell's gate and their own when : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L139 ]
[test: go when the plugin goes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L150 ]
[test: p starts a pomodoro, the title carries its clock, and Stop is offered in its place : https://github.com/SpecDriven/plugins/blob/main/plugins/pomodoro/test/plugin.test.tsx#L70 ]

## S33: A plugin puts text in front of the window title @v1 [proposed]

- Given: a plugin with text for the title is on — the Pomodoro, with the running interval's clock
- Then: the window title starts with that text, "24:59 · Focus · SpecDriven — Checkout", and follows it as it changes
- and the desktop window keeps it in front of the folder's name
- Otherwise: the plugin has no text right now, or is switched off, and the title is the page's alone

[test: joins every prefix that has text, in order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L160 ]
[test: follows the prefix as it changes, and is gone with the plugin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/shellExtensions.test.tsx#L201 ]

## S34: A plugin says which services it needs @v1 [proposed]

- Given: a shared service is something one plugin, or the app itself, provides for the others — the AI service (specs/agents/ai-service.feature.md) is the app's own — with a contract that has a version
- and a plugin's manifest names the services it provides and the ones it requires, each with a version: `"provides": { "greeter": "1.2" }`, `"requires": { "ai": "1" }`
- When: a plugin that requires a service is on, and the service is there at the same major version
- Then: the plugin runs, mounted after the plugin that provides the service whatever the tab order says
- When: the service is not there
- Then: the plugin stays on and does not run — no tab, no routes — and its row in Settings → Plugins says what it waits for and what would bring it: "Waiting for the greeter service — switch on Greeter", "… — install a plugin that provides it", or "… — Greeter is on but has not started"
- and it starts by itself once the service is there, and goes back to waiting when the plugin that provides it is switched off, removed or being rebuilt
- When: the service is provided at another major version
- Then: the plugin is refused and its row says why in red — "Needs the greeter service 1; Greeter provides 2", or for the app's own "Needs the ai service 2; this app provides 1 — update the app" — and it does not run against a contract it was not written for
- and with several folders open, a plugin waits in the folder whose list leaves its provider off, though the provider runs for another folder: its row says so there and its routes do not answer that window
- Otherwise: a manifest whose `provides` or `requires` is no map of service to version is refused like any other manifest the app cannot read

[test: a manifest's services are read as a map of service to version, and anything else is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L38 ]
[test: a requirement is met by the app or by a running provider of the same major : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L55 ]
[test: a plugin that waits says which service and what would bring it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L61 ]
[test: a service at another major is refused, with who has to move : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L77 ]
[test: a provider mounts before what requires it, whatever the tab order says : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L128 ]
[test: the app itself provides the AI service : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L148 ]
[test: a plugin waits for the service it requires and says which, then runs once its provider is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L206 ]
[test: a plugin goes back to waiting when its provider is switched off, and comes back with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L233 ]
[test: a rebuilt provider takes the plugins that need it down and brings them back on the new build : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L253 ]
[test: a service provided at another major refuses the plugin, with the reason on its row : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L266 ]
[test: a plugin that requires the app's AI service runs with no provider to switch on, and a later contract is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L283 ]
[test: with two folders open a plugin waits in the one whose list leaves its provider off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L296 ]
[test: a package says what it provides and requires in its manifest, and a map that reads as none is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L324 ]
[test: a plugin that is on and waits says which service it waits for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirementsPage.test.tsx#L116 ]

## S35: Switching a plugin on brings what it requires @v1 [proposed]

- Given: a plugin that requires a service, and an installed plugin that provides it and is off in this folder
- When: the first is switched on in Settings → Plugins
- Then: the plugin that provides the service is switched on with it, placed before it in the list — and so is whatever that one requires in turn
- and a service the app provides itself, or one a plugin already on provides, brings nothing
- Otherwise: no installed plugin provides the service at that major, and the plugin goes on alone and waits

[test: switching a plugin on names the providers to switch on with it, theirs too, providers first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L89 ]

## S36: Switching off a plugin others need asks first @v1 [proposed]

- Given: a plugin that provides a service, and another plugin on in this folder that requires it and has no other provider on
- When: the provider's switch is turned off
- Then: the app asks first — "Switch off Greeter?" with "Cards needs Greeter and will wait until it is back." — and switches it off only on a yes
- and the plugins named stay on and wait, each row saying so
- Otherwise: nothing on needs the plugin, or the app provides the service itself, and the switch goes off with no question

[test: the plugins that would wait without a provider are the ones on that no other provider serves : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirements.test.ts#L112 ]
[test: switching off a plugin another one needs asks first, and leaves it on when the answer is no : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirementsPage.test.tsx#L143 ]
[test: a plugin nobody needs is switched off without a question, and so is one whose service the app provides : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginRequirementsPage.test.tsx#L167 ]

## S37: Installing a plugin brings the plugin that provides what it needs @v1 [proposed]

- Given: a marketplace whose index says what each plugin provides and requires, as the plugins' manifests do
- When: a plugin is installed that requires a service nothing installed provides, and the marketplace lists a plugin that provides it at the same major
- Then: that plugin is fetched with it — and whatever it requires in turn — and the one consent names it: "It needs the greeter service, which Greeter v1.2.0 provides: Greeter is installed with it.", with the permissions Greeter declares
- and nothing is installed before the consent; a cancel throws every fetched plugin away
- When: the install is confirmed
- Then: the providers are installed first, each with its own install record, and are switched on in the open folder with the plugin that needs them, so it runs at once
- When: nothing installed and nothing in the marketplace provides the service
- Then: the consent says so — "It needs the greeter service, which nothing installed and nothing in <marketplace> provides. Installed, it waits until a plugin that provides the service is installed and on." — and the plugin installs and waits
- When: the plugin requires a service the app provides itself at another major — a plugin written for a later AI service
- Then: the install is refused with the reason, as for a plugin that needs a newer app, and nothing is left behind
- Otherwise: a provider that cannot be fetched refuses the whole install, naming it, and a provider that is installed already is not fetched again

[test: the index says what a plugin provides and requires, and a map that reads as none refuses it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L147 ]
[test: what is installed with a plugin is each provider the marketplace lists for a service nothing here provides : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L164 ]
[test: installing a plugin stages the plugin that provides what it needs, and one consent installs both : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L188 ]
[test: a provider that is installed already is not fetched again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L225 ]
[test: a service nothing provides is said before the install, and the plugin installs and waits : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L237 ]
[test: a plugin written for a later contract of the app's AI service is refused before it is installed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L251 ]
[test: a provider that cannot be fetched refuses the install, and leaves nothing staged : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L266 ]
[test: the consent names the plugin installed with it and what it declares, and a service nothing provides : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceRequires.test.ts#L280 ]

## S38: Removing a plugin others need says who will wait @v1 [proposed]

- Given: an installed plugin that provides a service another installed plugin requires
- When: Remove is pressed on it
- Then: the question that Remove always asks also names every installed plugin that needs it — "Cards needs Greeter and will wait until it is back." — whether or not that plugin is on in this folder, since the folder goes for every folder
- and on a yes the plugin is removed as any other, and the ones that needed it wait
- Otherwise: nothing installed needs it and the question reads as before

[test: the question says which installed plugins need it, and nothing is deleted on a no : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L496 ]
[test: a plugin nothing needs is asked about as before, and a yes deletes it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L505 ]

## S39: Plugins are classified by tags, and the experimental ones are listed when asked for @v1 [proposed]

- Given: a marketplace whose index gives some plugins tags — lowercase words joined by dashes, such as `atlassian`, `mcp` or `experimental` — beside their category
- When: the marketplace list is browsed
- Then: each row shows its tags after its name, every tag in a colour of its own, the same on every row, and `experimental` in the warning colour with a dashed edge
- and every tag the listed marketplaces use is offered above the lists, in alphabetical order with `experimental` last
- and a plugin tagged `experimental` is not listed; a line under the tags says how many are not: "2 experimental plugins are not listed — pick the experimental tag to see them."
- When: a tag is picked, above the lists or on a row
- Then: the lists show only the plugins that carry it; a second tag narrows them to the plugins that carry both, and Clear lists them all again
- and a marketplace none of whose plugins match says so: "None of its plugins is tagged atlassian and mcp."
- When: the `experimental` tag is picked
- Then: the experimental plugins are listed, narrowed by whatever other tags are picked, and install as any other
- Otherwise: an experimental plugin that is installed is listed without the tag, so it can be updated and removed, and so is one the Plugins page sent the user to find by name
- and a tag the app cannot read — not a word, or too long — is left off the row and the rest of the index is read; a marketplace with no tags has no filter
- and an agent plugin tagged `experimental` is not installed for a command found on this machine, nor offered in the agent pane

[test: a row's tags are read lowercased, once each, in the index's order; a row without any has none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L20 ]
[test: a tag that is not lowercase words joined by dashes is dropped, and the index still reads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L42 ]
[test: the tags to filter by are every tag the marketplaces use, alphabetically, experimental last : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L55 ]
[test: picked tags show the rows that carry all of them, and an experimental row waits for its own tag : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L63 ]
[test: an experimental row that is kept — installed, or asked for — is listed, but still narrowed by the other tags : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L78 ]
[test: each listed tag has a hue of its own, well apart from its neighbours and from experimental's amber : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplaceTags.test.ts#L85 ]
[test: a row shows its tags, each tag in a colour of its own, and the tags in use are offered above the lists : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L585 ]
[test: experimental plugins are not listed until the experimental tag is picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L610 ]
[test: picking tags narrows the lists to the plugins that carry all of them, from the bar or from a row : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L630 ]
[test: an experimental plugin that is installed, or was asked for by name, is listed without its tag picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L654 ]
[test: marketplaces whose rows carry no tags have no filter, and the browse-only list filters as any other : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L684 ]
[test: before the list is browsed there are no tags to pick : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginMarketplacePage.test.tsx#L697 ]
[test: an agent plugin tagged experimental is neither installed for its command nor offered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/autoInstall.test.ts#L249 ]

## S40: A plugin adds a tool for the images in a text @v1 [proposed]

- Given: a plugin that makes or changes images is on — Excalidraw, which draws diagrams (editor/excalidraw-support.feature.md) and marks up images (image-editor-markup.feature.md)
- When: the user writes in any editable Markdown editor
- Then: a tool that makes images has a button in the toolbar, which opens the tool's pane over the editor; saved, the image is uploaded and lands at the caret
- and an image the tool takes has the tool's button on it in the Preview tab and in the toolbar while the caret is in its link; saved, the changed image takes that image's place
- and the image picker also offers the kinds of file the tool opens, and one picked opens the pane on it
- and cancelling the pane leaves the text as it was
- and a published (read-only) body has none of the buttons
- and switching the plugin off takes its buttons and its files away

[test: the toolbar makes a new image, or changes the one the caret is in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L168 ]
[test: the preview puts one on each image a tool takes, in the tools' order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L180 ]
[test: a read-only body has none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L188 ]
[test: they go with the plugin, and so does an open pane : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L195 ]
[test: the image picker offers them, and one picked opens the pane on it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L208 ]
[test: a new image is uploaded and put at the caret, under its file's name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L223 ]
[test: a changed image takes the place of the one it was opened on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L233 ]
[test: an alt handed back with the file is the one shown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L240 ]
[test: the url of a stored image is pointed at with nothing uploaded, the alt kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L247 ]
[test: cancelling leaves the text as it was : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageTools.test.tsx#L255 ]
[test: is found from anywhere inside the link, both ends included : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L16 ]
[test: is nothing when the caret is in ordinary text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L24 ]
[test: gives the index the rest of the editing works in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L31 ]
[test: finds an <img> tag the same way : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L37 ]
[test: reads a CRLF source at the offsets the editor works in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L43 ]
[test: is the same answer whether the refs are parsed here or passed in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L51 ]
[test: repoints the nth image, leaving the rest of the text alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L65 ]
[test: repoints only that one when the text holds several : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L72 ]
[test: keeps a width the image was given, as the tag it was written in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L79 ]
[test: changes nothing when that image is no longer there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownImages.test.ts#L86 ]
[test: carries an edit button in the editable preview once the plugin is on : https://github.com/SpecDriven/plugins/blob/main/plugins/excalidraw/test/plugin.test.tsx#L76 ]
[test: is the only image offered it — an ordinary one is just an image : https://github.com/SpecDriven/plugins/blob/main/plugins/excalidraw/test/plugin.test.tsx#L94 ]
[test: edits the diagram the caret is in, naming it : https://github.com/SpecDriven/plugins/blob/main/plugins/excalidraw/test/plugin.test.tsx#L164 ]

## S41: A plugin loads part of its browser half on demand @v1 [proposed]

- Given: a plugin whose manifest names parts of its browser half under `lazy`, such as the pane that holds a large drawing library
- When: the app opens
- Then: the plugin's browser half loads and its parts do not
- When: the plugin asks for a part by its name
- Then: the part is fetched and the plugin gets what it exports; asked for again, it is not fetched again until the plugin changes
- and the part runs on the app's own React, and so does any library in it that needs React
- and an edit to a part's source is a new build of the plugin, as an edit to its other source is
- and `plugin build` and `plugin release` write the parts beside the two halves, so an app that cannot build loads them as shipped
- Otherwise: a part that brings a React of its own is refused, and the plugin's error names the part
- and only the parts the manifest names are served
- and a manifest is refused when a part's name is not lowercase words joined by dashes or is `host` or `client`, when its file is outside the package, or when there is no browser half to load it

[test: a part is built over the app's React, a library that requires it included, and loads when it is asked for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L121 ]
[test: a part is served at the plugin's revision, and only one the manifest names : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L147 ]
[test: an edit to a part's source is a new revision of the plugin : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L169 ]
[test: plugin build and release write the parts, and a runtime that cannot build loads them from dist/ : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L180 ]
[test: a part with a React of its own is refused, and still refused when it is looked at again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L196 ]
[test: a manifest's parts are checked by their names, their files, and a browser half to load them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginLazy.test.tsx#L221 ]

## S42: A plugin everyone had is installed on the first start @v1 [proposed]

- Given: a module that was built in and on for everyone, and is now a plugin of the SpecDriven marketplace
- When: the app starts and the plugin is not installed, on a new install as much as after an update
- Then: the app installs it from the marketplace by itself, and it is on in the data folder
- and a folder that had it switched off while it was built in keeps it off
- When: the user removes the plugin
- Then: it stays removed on later starts, also when the user had installed it by hand
- and installed again from the marketplace, it is on again
- Otherwise: a start that cannot reach the marketplace opens without the plugin, says so in the log, and the next start tries again
- and nothing is installed this way in the hosted app, the demo or the read-only site, or with `SPECDRIVEN_NO_AUTO_INSTALL=1`

[test: one for everyone is installed whatever the profiles say, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L283 ]
[test: Excalidraw is for everyone, and the only one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L295 ]
[test: one for everyone that could not be reached is tried again next start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L301 ]
[test: one for everyone the user installed by hand is not brought back once removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L314 ]
[test: a new install has a plugin everyone had, on; removed it stays removed, and installed again it is on again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L510 ]
[test: a folder that had it switched off while it was built in keeps it off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L527 ]
[test: a start that may not reach the marketplaces installs nothing for everyone either : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L538 ]

## S43: The hosted app loads the plugins its image carries @v1 [proposed]

- Given: the hosted app, whose image names a folder of plugins its operator chose
- When: a person opens the app
- Then: Settings → Plugins lists those plugins and says they come with the app, and the ones made to be on for everyone are on
- and one the person switches off stays off
- and their browser halves are served from the image, with no copy in the person's folder
- and each is the release the app names, by version and checksum: one that cannot be downloaded, or is not that release, stops the image from being built
- and a plugin with a server half runs whole when the operator allowed that release's server half
- Otherwise: a plugin with a server half that was not allowed is refused with the reason, and its code is not run
- and no other plugin folder is read: not the person's own, the data folder's, nor one the settings name

[test: a hosted worker serves the image's plugins from where they lie, and reads no other folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L83 ]
[test: a plugin with a server half is refused in the hosted app, and its code is not run : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L119 ]
[test: the image's folder is a hosted worker's alone, and only as a full path : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L131 ]
[test: a worker the gateway starts has the image's plugins : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L183 ]
[test: a pinned release is downloaded at its commit and unpacked into a folder of its own : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L49 ]
[test: a release that is not the pinned one stops the image's build, with nothing unpacked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L62 ]
[test: a release a worker would refuse stops the image's build : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L69 ]
[test: the image takes them in where its workers look, and Excalidraw is one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L82 ]
[test: a server half the image names runs in the worker, and one it does not name is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L190 ]
[test: a list of server halves that cannot be read allows none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePlugins.test.ts#L216 ]
[test: a release whose row allows its server half is taken in, and named for the workers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L100 ]

## S44: A plugin takes a tool's links as its own @v1 [proposed]

- Given: a plugin that is on in the open folder and claims a tool, as qTest's does with links written `[qTest:TC-42](url)`
- When: a feature is open
- Then: the plugin's own chip stands in the feature's header, and its own field in the scenario editor
- and a scenario's card shows the link under that tool, opening in a new tab
- and the plugin can link the feature, link the scenario or remove either link; the ticket and every other link stay as they are, and the link lands in the `.feature.md` like any other
- and a field with something typed that is no link yet stops Propose and Publish, and shows why
- and once the plugin is off, its links show among the tickets (external-links/project-management-jira-linear-etc.feature.md "A link no plugin claims shows among the tickets")
- and the plugin can keep a record of its own on the feature, which is not written into the `.feature.md`
- Otherwise: a ticket entered under that tool, or the tool named as the project management tool, is refused with the plugin's reason
- and with the plugin off, nothing is refused on its behalf, and a file reads the same whether it is on or off

[test: the plugin's chip saves and removes the feature's link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/linkPrograms.test.tsx#L249 ]
[test: the plugin's field makes the scenario's link, and a half-filled one stops Publish with its reason : https://github.com/SpecDriven/specdriven-app/blob/main/tests/linkPrograms.test.tsx#L266 ]
[test: a ticket can't go under the plugin's tool, and without the plugin its links are tickets like any other : https://github.com/SpecDriven/specdriven-app/blob/main/tests/linkPrograms.test.tsx#L294 ]
[test: is read by the tool's name, whatever its case, on a feature and on a scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L29 ]
[test: is set, replaced and cleared with every other link left alone, and the file round-trips : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L38 ]
[test: is refused when it is no link, or another tool's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L52 ]
[test: answers by name, for the folders the plugin is on in, until it is taken away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L61 ]
[test: a claimed tool is neither the project management tool nor a ticket's, with the plugin's sentence : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L116 ]
[test: a plugin's record is kept with the feature, out of the file, each plugin its own : https://github.com/SpecDriven/specdriven-app/blob/main/tests/programLinks.test.ts#L128 ]

## S45: A plugin too old for the app is updated by itself @v1 [proposed]

Some versions of a plugin would do harm in a newer app: qTest before 2.0.0 looks for a feature's test cases where the app no longer keeps them, so publishing would create every test case again and delete the ones made before. For such a plugin the app names the oldest version it works with.

- Given: an installed plugin is older than the oldest version the app works with
- When: the app starts
- Then: the plugin does not run — wherever it comes from: the marketplace, a linked folder or the data folder
- and one from a marketplace is updated to the newest version the app can run, without asking, also when the user had held it at the old version, or the settings have given the marketplace another name since; then it runs as before
- and the other plugins with an update are still asked about first
- Otherwise: when no update can be fetched, the plugin stays off, Settings → Plugins shows it with the version needed and the version there, the log says why, and the next start tries again
- and the version list in Settings → Plugins does not offer a version that old, and asking for one leaves the installed version in place

[test: a start updates it before it ever runs, one held at the old version too, and asks nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L147 ]
[test: offline it stays off with the reason, and a later start that reaches the marketplace updates it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L174 ]
[test: one installed while the marketplace had another name is updated from it all the same : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L202 ]
[test: a marketplace that has no newer one leaves it off, and says so in the log : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L218 ]
[test: an update that fails is logged and leaves the plugin off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L230 ]
[test: it never runs from a linked folder or a data folder's own plugins either : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L249 ]
[test: a running copy put back to an old version stops with the rebuild : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L267 ]
[test: an old version can't be picked in the marketplace list, and asking for it leaves the newer one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L280 ]
[test: only qTest names a minimum, and a copy that names no version is below it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginTooOld.test.ts#L138 ]

## S46: A plugin that changed its id stays switched on @v1 [proposed]

The GitHub issues plugin was `issues` and is now `github-issues`. A list saved under the old id still means it.

- **Given** a folder's saved plugin list names GitHub issues as `issues`
- **When** the app reads the list
- **Then** GitHub issues is on for that folder, as `github-issues`
- and a list that names both has it once
- and the Issues tab, when it was the one left open, is still the one shown, and issues opened lately are still under Recent in the command palette

[test: a list that names the Issues plugin by its old id has GitHub issues on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L373 ]
[test: the Issues tab left open and a Recent issue are kept from before the plugin's id changed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsPlugin.test.tsx#L527 ]
