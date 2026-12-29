# Data format

**Updated by:** vydra

- an older app stops at data a newer app wrote, and tells the user to update

The app syncs the data folder every minute: it migrates, absorbs markdown
edits into the documents, and commits and pushes everything with
`git add -A`. An older app that half-understands newer data would rewrite it
and push the damage to the whole team, so it must notice and stop.

The data folder says which format it is in, in
`.specdriven/data-format.yaml`:

    format: 5
    minAppVersion: "0.1.345"

`format` is a number raised by hand only when a release changes the data in a
way an older release would misread — a document schema bump, a layout
migration, a new required grammar, an Automerge major upgrade. It is not the
app version, so teammates on different releases keep working together until
a real break. `minAppVersion` is the release that raised it: what the update
screen asks for. A folder with no marker is in format 1, so the marker first
appears with the first release that raises the format past 1.

Releases up to 0.1.150 predate the marker and cannot be stopped this way.
Releases before format 4 read the marker from `.specdriven/data-format.json`
instead, so that file stays beside the YAML one as a tripwire, saying the
same.

Formats so far:

- 1: everything up to the scenario numbers.
- 2: scenario headings carry their position, `## S1: <name> @v1 [published]`
  (crud-feature.md "Feature file format"). An earlier release reads the
  number as part of the name and would rewrite the file without it.
- 3: a markdown file names a stored image by its path in the repo,
  `/.images/<name>` (editor/images.md "an image shows where GitHub renders
  the file"). An earlier release reads that as an edit to the body: it
  writes a published scenario's file back, and shows no image for the rest.
- 4: the project settings are in `project-settings.yaml`, and the marker in
  `.specdriven/data-format.yaml` (project-settings.feature.md "A settings file
  from before YAML is converted"). An earlier release cannot see either: it
  would make an empty `project-settings.json` and push it.
- 5: every link of a feature or scenario is in one list, whatever the tool
  ("Every link moves into one list" below). An earlier release looks for the
  tickets and the qTest test case where they used to be, finds none, and
  would write the files without them.

## S1: A blocked app does not push @v1 [implemented]

**Updated by:** vydra

A folder is blocked while its data is in a newer format than this app reads. The app keeps pulling the folder, and writes nothing to it or to git.

- Given: this app has a markdown edit on disk that it has not committed yet
- and a teammate on a newer app pushes a marker with a higher `format`
- When: this app's sync tick pulls that commit
- Then: the tick ends right after the pull: it does not migrate the data, import markdown edits into the documents, run the plugins' sync passes, commit, or push
- and the edit stays on disk as it is, uncommitted

While the folder is blocked:

- an API request that would write to the folder is refused with `409 app-outdated`
- the requests that write nothing to the folder still work: switching folders, Sync, sign-in, the log, the data viewer and updating the app
- changes from a live-sync peer are not written to the documents or the markdown files

The folder is unblocked when it returns to a format this app reads:

- Given: the teammate reverts the marker and pushes
- When: this app's next sync tick pulls the revert
- Then: the tick runs in full, and commits and pushes the edit it had left

[test: a blocked app does not push : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L78 ]
[test: the API refuses writes to a blocked folder and marks its reads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L136 ]
[test: switching folders, Sync, sign-in, the log, the data viewer and updating the app still work : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L168 ]
[test: a live-sync peer's operations are not absorbed while the folder is blocked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/automergeNetsync.test.ts#L254 ]
[test: later ticks keep pulling, so a rolled-back folder syncs again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L99 ]
[test: a folder rolled back to this format is unblocked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L134 ]

## S2: A newer Automerge document is refused @v1 [proposed]

- Given: a feature, page or test-management document whose `schemaVersion`
  is newer than this app reads — from git, or from a live-sync peer
- When: the app loads it
- Then: it is not migrated, projected or saved
- and the folder is blocked as if its marker were newer, even when the
  marker says nothing

[test: a newer Automerge document is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L180 ]
[test: a document in this app's schema loads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L198 ]
[test: the data format is pinned to the schema versions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L52 ]
[test: a too-new document rejects with the DataTooNewError itself : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/docStore.test.ts#L140 ]

## S3: Data saved by a newer app blocks App from opening @v1 [proposed]

**Updated by:** vydra

- Given: a data folder whose marker names a format newer than this app's
- When: the app starts on it, the user opens it, or a teammate's push raises
  it while the app is open
- Then: the update screen takes the place of the app

![image](/.images/image-b4139b96.png)

on backend:

- and `/api/state` reports `dataFormat: { ok: false, minAppVersion }`, and
  every other API answer carries the `X-SpecDriven-Data-Too-New` header, so
  the next request the page makes puts the screen up
- and a marker git left conflict markers in reads as its highest format

[test: data saved by a newer app blocks this one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L126 ]
[test: data saved by a newer app blocks this one at start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L202 ]
[test: a marker git left conflict markers in reads as its highest format : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L157 ]
[test: an answer carrying the header reports the version it asks for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L131 ]
[test: an empty header still reports, with no version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L140 ]
[test: ordinary answers pass through, and stopping restores fetch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L149 ]
[test: server and client agree on the blocked-folder header : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L66 ]
[test: an unreadable marker is ignored : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L174 ]
[test: a folder in this format opens as usual : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L214 ]

## S4: The update screen says what to install @v1 [proposed]

- Given: the update screen
- Then: it names the version the folder needs and the one running
- and on macOS and Linux it shows the `curl … install.sh | sh` line, on
  Windows the `irm … install.ps1 | iex` line, each with a Copy button, and in
  the desktop app a link to the latest release
- and where the app can update itself, "Install & restart" leads, the same
  button as on the Updates page: it checks for the newest release, installs
  it and shows the installer's progress in place of the instructions, then
  "Restart now"; where it cannot, the instructions above are the way
- and "Check again" runs a sync and reopens the folder if it is no longer
  blocked

[test: it names the version the folder needs and the one running : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L54 ]
[test: macOS and Linux get the curl installer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L98 ]
[test: Windows gets the PowerShell installer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L104 ]
[test: the desktop app points at the latest release : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L112 ]
[test: a folder that names no version still says to update : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L92 ]
[test: where the app can update itself, Install & restart leads, as on the Updates page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L63 ]
[test: where it cannot, Check again is the one button and the instructions stay : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L68 ]
[test: once Install & restart is pressed, the installer's progress and Restart now take the instructions' place : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appOutdated.test.tsx#L74 ]

## S5: The format marker is written on first sync @v1 [proposed]

- Given: a data folder whose marker is older than this app's format, or that
  has none while this app's format is past 1
- When: the app's sync tick has brought it up to this format
- Then: the marker is written with this app's format and version, and rides
  the tick's commit
- and a folder with no marker — the first format — is raised to this app's
  format on its first tick, now that the format is past 1 (the scenario
  numbers); while the format was 1, no marker was written, so no repo got a
  commit that said what a missing file already said
- and a marker newer than this app's is never lowered

[test: the format marker is written on first sync : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L108 ]
[test: a folder in the first format is raised to this app's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L76 ]
[test: a compatible tick raises a first-format folder to this app's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormatGuard.test.ts#L124 ]
[test: an older marker is raised; a newer one is never lowered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L116 ]
[test: a folder with no marker is in the first format : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L70 ]

## S6: An app from before YAML stops at the JSON tripwire @v1 [proposed]

- Given: a data folder whose marker is `.specdriven/data-format.json`, from
  an app before format 4
- When: this app's sync tick raises the folder to its format
- Then: it writes `.specdriven/data-format.yaml` with this app's format and
  version, and writes the same into `.specdriven/data-format.json`
- and an app from before format 4, which reads only the JSON file, shows the
  update screen for this app's version instead of writing to the folder
- and until the tick converts it, the JSON marker is read as the folder's
- and when the two files disagree, the higher format is the folder's, and a
  YAML marker git left conflict markers in reads as its highest format

[test: the JSON marker of a folder from before YAML is converted, and stays as a tripwire : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L89 ]
[test: a folder in the first format is raised to this app's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L76 ]
[test: whichever marker names the higher format is the folder's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L99 ]
[test: a YAML marker git left conflict markers in reads as its highest format : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L142 ]

## S7: Every link moves into one list @v1 [proposed]

- Given: a data folder from before format 5, where a feature's tickets and
  its qTest test case were kept apart
- When: this app opens it or syncs it for the first time
- Then: each feature and scenario has one list with the same links, and what
  qTest's publishing remembered of a feature is kept
- and the `.feature.md` files are not touched, whichever way "Publish
  external links" is set
- and published scenarios stay published, at the same version
- and a link line that stood in a scenario's text only because the scenario
  already had a link becomes a link, when it is of another tool
- and two people opening the folder at the same time end with the same
  links, each once, and with what each of them changes next
- and a link set in an earlier release that had not synced yet is taken in
  when it arrives

[test: the tickets, the test case and its module's parent, each under a key of its own as format 4 had them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L59 ]
[test: the feature's one ticket, from before several : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L79 ]
[test: no link at all, and no scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L86 ]
[test: schema 2's `scenarios`, and schema 1's flags for the status : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L92 ]
[test: under a published scenario becomes its link, and the scenario is still published as it reads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L108 ]
[test: a second line of the same tool stays text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L123 ]
[test: a feature's second test case joins its links : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L129 ]
[test: the file keeps its bytes, and the next save keeps the conversion : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L185 ]
[test: with Publish external links off the file stays without links, and none is lost : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L200 ]
[test: converting the same document make the very same change, and keep what each edits next : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L222 ]
[test: converting copies that had moved apart end the same, with every link once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L237 ]
[test: one still on the old format has the links it set afterwards taken in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/automerge/linkConversion.test.ts#L246 ]
[test: a document from before the list is migrated by the first change : https://github.com/SpecDriven/specdriven-app/blob/main/tests/featureTickets.test.ts#L118 ]
