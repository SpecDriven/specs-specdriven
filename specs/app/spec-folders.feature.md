# Spec folders

**Created by:** vydra

**Updated by:** vydra

Support opening and switching between multiple specifications folders. (Currently called data directory)

<img src="/.images/image-c9aa1fcb.png" alt="image" width="516">

## S1: Open a folder from the File menu @v1 [proposed]

A folder is opened with File → Open Folder… in the desktop app, which opens it in a window of its own. The web version has no File menu: "Open folder…" in the recent folders menu asks for the folder's path (or a GitHub url) instead. There is no "Manage folders" dialog.

A folder opens as a specification folder when specdriven.app keeps its data in it: its `.specdriven` folder holds the Automerge store or the data format marker. Every other folder opens as a code repository (code-repo-mode.feature.md), with the Specs tab hidden. Nothing is asked; a code folder becomes a specification folder only on purpose, with "Initialize as Specs Folder…" (code-repo-mode.feature.md "Initialize a code folder as a specs folder").

[test: File holds New Window, Open Folder… and the recent folders, each opening a window : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appMenu.test.ts#L45 ]
[test: a window opening the folder it was opened for does not show the first-run screen : https://github.com/SpecDriven/specdriven-app/blob/main/tests/startFolder.test.tsx#L196 ]
[test: any other folder opens as code, nothing asked — empty, named specs-…, or holding notes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/folderKind.test.ts#L125 ]
[test: the web version's ▾ menu opens a folder by path and initializes a code folder; Manage folders is gone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/folderMenu.test.tsx#L155 ]
[test: the desktop app's ▾ menu has no Open folder… — File → Open Folder… does that — and File → Initialize asks the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/folderMenu.test.tsx#L184 ]

## S2: The recent folders menu @v1 [proposed]

The ▾ beside the folder name lists the 10 newest folders the app knows: the specification folders and the code repositories on one list, most recent first, the open one first and ticked. Each entry carries an icon for its kind — a book for a specification folder, a code folder for a code repository — named in its tooltip. The same path opened both ways is two entries, one per kind. A folder cloned from a GitHub url is listed by its url. File → Open Recent in the desktop app lists the same folders.

[test: keeps well-formed entries in order and drops the rest : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specFolders.test.tsx#L60 ]
[test: spec folders and code repositories make one list, the open one first, then newest first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoMode.test.ts#L150 ]
[test: the stored list is cleaned, each path once per kind, at most 10 of each kind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoMode.test.ts#L184 ]
[test: an older file's two lists and open times become the one list, in the order it showed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoMode.test.ts#L205 ]
[test: GET /api/state lists spec folders and code repositories together, newest first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoMode.test.ts#L328 ]
[test: GET /api/state says where each GitHub url on the list is cloned : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L176 ]

## S3: One entry per repository @v1 [proposed]

A spec data repo is on the folder list once. Its GitHub url and a folder on this computer for the
same repository — the url's own clone opened by its path, or another checkout whose origin is that
url — are one entry: the one opened last stays, the other leaves the list.

The coding agent pane offers the data repo's folder once too: for a GitHub url, the folder it is
cloned to.

[test: a url and its own clone opened by path are one entry, the open one kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L398 ]
[test: a checkout whose origin is the url is the same repository, in any remote form : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L412 ]
[test: other repositories stay apart, even urls that share a clone folder name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L426 ]
[test: picking the clone folder by path replaces the url on the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L434 ]

## S4: Switch spec folder @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

When switching spec folders, the app will bring up a modal dialog indicating the progress of loading the new dataset.
All other operations are blocked.

A path that names no folder is not opened silently: the app says there is no folder there and asks
whether to create it as a new, empty spec folder. Declining keeps the current folder open.

[test: nothing on it can be pressed — no buttons, and it says the rest waits : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specFolders.test.tsx#L57 ]
[test: a missing folder is refused with a 404, nothing made, the open folder kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L336 ]
[test: createDataRepo makes the missing folder and opens it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L351 ]
[test: a path to a file is not a folder to open, even with createDataRepo : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L361 ]
[test: a modal dialog names the folder being opened and the step it is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specFolders.test.tsx#L23 ]
[test: the steps read done → current → pending as the switch advances : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specFolders.test.tsx#L35 ]
