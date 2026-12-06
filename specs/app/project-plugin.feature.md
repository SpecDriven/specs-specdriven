# Project tab

A specifications folder names the code repositories that implement it
(app/project-settings.feature.md). The **Project** plugin shows the default
one's files on a tab of its own, beside Specs, so a spec and the code that
implements it are read in one window.

The tab is the Files tab of code repository mode
(app/code-repo-mode.feature.md) pointed at the folder's code repository: the
same tree, the same code editor with its highlighting, autosave and "changed
on disk" notice, the same Open in IntelliJ, Git Pull and searches
(app/code-search.feature.md). Only its place differs — its urls start with
`/project`, since `/` is the specifications folder's home.

The app runs no git of its own in the code repository: an edit is saved to
the file in place, and committing it is the developer's. The tab is offered
only where the app runs on the developer's own machine — not in the demo,
the hosted app or the read-only site.

## S1: Project is a built-in plugin @v1 [proposed]

- Given: a specifications folder open in the app
- When: the user opens Plugins
- Then: Project is listed as a built-in plugin, switched off until the user
  turns it on
- and switched on, a Project tab joins the sidebar where the plugin sits in
  the list, with `g f` to reach it
- and switched off, the tab, its key and its urls are gone, and the code
  repository's files are left as they are

[test: Project is a built-in plugin, off until it is turned on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L109 ]
[test: the Project routes are there only while the plugin is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L116 ]
[test: switching the Project plugin off takes its tab and gives the files routes back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L134 ]
[test: a hosted worker serves no code repository through the Project routes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L248 ]

## S2: The Project tab lists the code repository's files @v1 [proposed]

- Given: Project switched on, and a default code repo in Project settings
  whose folder is on this machine
- When: the user picks the Project tab
- Then: the navigation pane shows that repository's folders and files as a
  tree, folders first, each folder opened and closed in place — all of its
  files, whichever folder they are in
- and `.git` is never listed, nor anything the repository's `.gitignore`
  files exclude
- and the tab's home, `/project`, opens the repository's README.md when it
  has one
- and with several code repos listed, the tab shows the default one

[test: the Project tab is told which code repository the folder has : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L124 ]
[test: the code repository's tree is listed without .git or what it ignores : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L130 ]
[test: the Project tab shows the default code repo of Project settings : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L231 ]
[test: a folder with a code repository gets the Project tab, reading the plugin's routes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L96 ]
[test: the Project tab's tree and search results link to its own urls : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L61 ]
[test: the Project tab's sidebar and empty pane carry its name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L83 ]

## S3: A file opens in the code editor @v1 [proposed]

- Given: the Project tab showing the code repository
- When: the user picks a file
- Then: it opens in the editor pane in the code editor a code repository
  opened directly has, coloured by its language, at `/project/<path>`; the
  trail starts at the code repository's name
- and an edit is saved to the file in place on the autosave interval, at
  once on ⌘S, and when the file is left
- and a file that changed on disk since it was opened is not overwritten:
  the pane asks whether to reload it or save over it
- and Open in IntelliJ opens the file in IntelliJ IDEA at the cursor's line
- and nothing outside the code repository, and nothing inside its `.git`,
  can be opened or saved through the tab

[test: a file of the code repository opens and saves in place : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L141 ]
[test: the Project routes serve nothing outside the code repository : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L164 ]
[test: Open in IntelliJ from the Project tab runs idea on the code repository's file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L211 ]
[test: the Project tab's urls are /project for home and /project/<path> for a file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L49 ]

## S4: Search the code repository from the Project tab @v1 [proposed]

- Given: the Project tab showing the code repository
- When: the user presses ⇧⌘F and types
- Then: the results take the tree's place — each file with its matching
  lines — and a result opens the file at that line, the match selected
- and the command palette opened from the tab finds the repository's files
  by name

[test: the code repository's files are found by name and searched by text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L196 ]

## S5: The tab follows the folder's code repository @v1 [proposed]

- Given: Project switched on
- When: the folder names no code repo, or the default one's folder is not on
  this machine
- Then: there is no Project tab
- and when Project settings names one, or its clone finishes, the tab shows
  without a reload
- and when another repo is made the default, the tab shows that one
- and when the last one is removed, the tab goes, and a view of it goes home

[test: a folder with no code repository on disk has no project to show : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L217 ]
[test: the Project tab comes and goes with the folder's code repository : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L111 ]

## S6: A code repository opened directly keeps its Files tab @v1 [proposed]

- Given: Project switched on
- When: the user opens a code repository in place of the specifications
  folder
- Then: the navigation pane shows that repository's Files tab alone, as
  before, and no Project tab
- and back in the specifications folder, the Project tab shows its code
  repository again

[test: a code repository opened directly keeps its own routes, and the Project routes have no folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L241 ]
[test: a code repository opened directly shows its Files tab, not the Project tab : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectTab.test.tsx#L144 ]

## S7: A markdown file has a Preview @v1 [proposed]

- Given: the Project tab showing the code repository
- When: the user opens a `.md` file
- Then: the editor has Write and Preview tabs, as a page has; Preview shows
  the file rendered, as a page's Preview renders a page
- and a link to another file of the repository — beside the file, or from
  its top when it starts with `/` — opens that file on the tab; a web link
  opens in the browser
- and an image stored in the repository shows in the preview; nothing
  outside the repository is shown
- and the next markdown file opens on the tab last picked; any other file
  has no tabs

[test: a markdown file offers a Preview, any other file does not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L26 ]
[test: a link or an image in a markdown file names a file beside it, or from the repository's top : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L31 ]
[test: the preview shows a file's link as the tab's url and its image from the files routes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L44 ]
[test: the markdown renderer shows links and images with the caller's urls, and pages' as before : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L54 ]
[test: a markdown file has Write and Preview tabs, Preview rendering it with its links and images naming the repository's files : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L170 ]
[test: the last view picked is the one the next markdown file opens on; any other file has no tabs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/filesMarkdownPreview.test.tsx#L199 ]
[test: a markdown Preview's images are served from the code repository, and nothing else is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectPlugin.test.ts#L173 ]

## S8: HTML in a markdown file is rendered @v1 [proposed]

- Given: a markdown file of the code repository that carries HTML, as a
  README does — `<p align="center">` around its logo, `<details>`, a
  `<table>`, `<kbd>`, `<br>`
- When: the user opens its Preview
- Then: the HTML is rendered as GitHub shows it — centred, folded, laid out
  — and no tag is left showing as text
- and markdown between an element's opening and closing tags, after a blank
  line, is rendered as markdown inside it
- and a script, a style, an embedded frame, an event handler and a
  `javascript:` link are left out; a tag the preview does not know is
  dropped and its text kept
- and a badge — an image that is a link, `[![alt](image)](link)` — shows
  as a linked image
- and a `#heading` link scrolls to that heading of the file
- and a page's Preview is unchanged: there HTML shows as written, but for an
  image and coloured text

[test: HTML in a markdown file is rendered, a centred logo and line, keys and a line break : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L22 ]
[test: markdown inside an open HTML element is rendered as markdown, a code fence in it left alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L42 ]
[test: an HTML table, a preformatted block and a tag written over several lines are read as HTML : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L72 ]
[test: a script, a style, an event handler and a javascript link are left out of the preview : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L97 ]
[test: a tag nobody closed, a tag in prose and a comment do not swallow the text after them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L118 ]
[test: an image that is a link shows as a linked image, in a file and on a page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L142 ]
[test: a page's preview shows HTML as written, but for an image and a coloured span : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L151 ]
[test: a line starts an HTML block with a block tag, a comment or a tag alone on it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L172 ]
[test: the HTML tree closes what the next tag ends, and keeps a <pre> open over blank lines : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L184 ]
[test: a #heading link names the heading as GitHub does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L197 ]
[test: nothing that runs, embeds or takes input is on the list of tags the preview renders : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdownHtml.test.tsx#L161 ]
