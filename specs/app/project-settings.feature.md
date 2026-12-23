# Project Settings

**Updated by:** vydra

- every data folder's project-settings.yaml, edited from the user menu

A data repo describes its project in `project-settings.yaml` at its root:
the people working on it, the code repositories that implement its specs,
and whether the feature files carry authorship. The file is checked in, so
every teammate's app reads the same project.

The app makes the file for every data folder it opens, and **Project
settings** in the user menu edits it in the editor pane, the way Settings
does: every control saves the moment it changes, and the next sync commits
and pushes the file like any saved change.

```yaml
members:
  - name: Ada Lovelace
    email: ada@acme.example
code-repos:
  - ../acme-app
  - ../acme-mobile
default-code-repo: ../acme-app
authors-in-markdown: true
```

The file is YAML, like the app's own settings file. A data folder from
before keeps it as `project-settings.json`, which the app converts the first
time it opens the folder.

A code repository is optional, and there may be several. One is the
default: where a coding session runs, whose GitHub issues the Issues tab
shows, and where test links resolve. The app assumes a code repo is checked
out beside the data repo, so a repo is stored as a path relative to the data
folder — `../acme-app` — which holds for every teammate with the same layout.

## S1: A code repo's specs symlink is created and removed from the editor @v1 [proposed]

- Given: a code repository listed in Project settings whose folder exists
- Then: its row says what sits at `<code repo>/specs`: no symlink, a symlink
  to this data folder's spec tree, a symlink to somewhere else, or a real
  folder
- When: the user clicks **Create symlink** on a repo with none
- Then: `<code repo>/specs` becomes a relative symlink to the data folder's
  `specs` tree — `../acme-specs/specs` for checkouts side by side — so the
  code sees the specs it implements
- When: the user clicks **Remove symlink** on a repo whose `specs` is a symlink
- Then: the symlink is removed, whatever it pointed at
- and a real `specs` folder is never removed or replaced: the row says it is
  a folder and offers neither
- and a folder that is not there offers neither either

[test: the four states are missing, linked here, linked elsewhere and a real folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsLink.test.ts#L27 ]
[test: the specs link row says what is at <code repo>/specs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L77 ]
[test: create makes a relative link to the data repo's spec tree, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsLink.test.ts#L44 ]
[test: remove unlinks a symlink, whatever it points at, and refuses a real folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/specsLink.test.ts#L59 ]
[test: shows each repo's specs link and saves every change the moment it is made : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L129 ]
[test: a refusal shows as the error line and leaves the page as it was : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L248 ]

## S2: Add and remove code repositories @v1 [proposed]

- Given: the Project settings page
- When: the user adds a repository — by typing a path, or browsing to its
  folder where the app has a native chooser
- Then: it is written to `code-repos`: a bare name is taken as a checkout
  beside the data folder (`acme-app` → `../acme-app`), and a folder picked
  under the data folder's parent is stored relative the same way
- and a row shows the path, the folder it resolves to, and **not found** when
  the folder is not there
- When: the user removes a repository
- Then: the project stops naming it; the folder and its symlink stay as they
  are
- and the first repository added becomes the default
- and the agent pane offers every listed repository as a folder to run in

[test: code repos are stored relative when beside the data repo, the default only when not first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L178 ]
[test: a sibling path, a nested one and a stranger's are stored as the file should hold them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L198 ]
[test: a bare folder name is a sibling of the data folder; paths are kept as typed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L60 ]
[test: the folder menu offers the code repo, the data repo, then folders sessions used : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L685 ]

## S3: Choose the default code repository @v1 [proposed]

- Given: two or more code repositories listed
- When: the user picks **Default** on one of them
- Then: `default-code-repo` names it — written only when it is not the first
  of the list, which is the default otherwise
- and coding sessions, the Issues tab, IntelliJ test links and the entity
  scan all use the default repository

[test: code-repos lists several, the first the default unless default-code-repo says otherwise : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L47 ]
[test: a code repo named in project-settings.yaml is where the desktop session opens : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentSession.test.ts#L127 ]

## S4: Edit the project members @v1 [proposed]

- Given: the Project settings page
- When: the user adds a member as a name, with the email in angle brackets
  if they like, or removes one
- Then: `members` holds them as `{ "name", "email" }` objects, in order,
  without duplicate names
- and a feature's Assigned dropdown offers the new list

[test: members are written as objects, in order, without duplicates : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L206 ]
[test: a member is a name, with the email in angle brackets : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L70 ]

## S5: Open Project settings from the user menu @v1 [proposed]

- Given: the app with a data folder open
- When: the user picks **Project settings** in the user menu
- Then: the page takes the editor pane at `/project-settings`, with the code
  repositories, the members and the feature-file authorship switch — the
  same switch Settings has, writing the same key
- and in the demo and on the read-only site the page shows the settings
  without the controls

[test: where the settings are read-only, the rows show and the controls do not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L372 ]
[test: project settings routes match GET and PUT, and the specs link its POST : https://github.com/SpecDriven/specdriven-app/blob/main/tests/api.test.ts#L27 ]

## S6: The settings file is created for every data folder @v1 [proposed]

- Given: a data folder with no `project-settings.yaml` and no `project-settings.json`
- When: the app opens it — the sync at start, or the tick after switching
  to it
- Then: the file is made with no members and no code repositories, and the
  next sync commits and pushes it like any saved change
- and a file that is there is never touched, even one that does not parse,
  which is someone's to fix by hand
- and the demo's dataset, which ships its own, is left alone

[test: makes the empty settings once and never touches a file that is there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L87 ]
[test: the reload tick makes it for a data folder that has none, but not in the demo : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L158 ]
[test: a file that does not parse is refused rather than overwritten : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L212 ]
[test: project-settings.yaml is named alone and stays out of a shared title : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L151 ]

## S7: The single code-repo key keeps working @v1 [proposed]

- Given: a settings file from before, with `code-repo: ../acme-app`
- Then: it reads as a list of that one repository, the default
- When: the page saves the repositories
- Then: the file holds `code-repos` instead, and the older key is dropped

[test: the older single code-repo key reads as a list of one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L72 ]
[test: a bare member list becomes an object, and the authorship switch keeps the other keys : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L221 ]

## S8: A code repo that is not on this computer is offered for cloning @v1 [proposed]

- Given: a data folder whose project settings name a code repository whose
  folder is not on this computer — `../acme-app` beside a data repo cloned
  from GitHub, say
- When: the app opens the data folder — at start, or on switching to it
- Then: it asks once per missing repository, the default first, whether to
  clone it, naming the folder it is cloned into
- and the url is filled in from the data repo's own GitHub owner with the
  repository's folder name — `https://github.com/acme/acme-app` beside
  `github.com/acme/acme-specs` — and can be changed before cloning
- When: the user confirms
- Then: the clone runs in the background, through the app's GitHub sign-in
  as the data repo's clone does, and Project settings opens with the row
  saying it is cloning
- and once the folder is there the row shows it found, with its specs
  symlink state, and coding sessions and the Issues tab can use it
- and a clone that fails says why on the row, leaves no half-made folder,
  and offers **Try again…**
- and a row whose folder is missing offers **Clone…** on the Project
  settings page at any time
- and a clone never lands on a folder that is there, and the demo, the
  read-only site and a hosted worker offer none

[test: the suggested url is the data repo's GitHub owner with the code repo's folder name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoClone.test.ts#L51 ]
[test: a GitHub url is cloned by its canonical url, any other url as typed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoClone.test.ts#L63 ]
[test: the clone runs in the background and its job clears once the folder is there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoClone.test.ts#L72 ]
[test: a failed clone keeps its error and leaves no half-made folder behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoClone.test.ts#L100 ]
[test: the route starts the clone, and the folder counts as missing until the clone is done : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoClone.test.ts#L122 ]
[test: a missing repo is cloned from the suggested url, shows the clone running, then is found : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L269 ]
[test: a failed clone shows its error with a way to try again; nothing is offered where cloning is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L333 ]

## S9: A settings file from before YAML is converted @v1 [published]

**Updated by:** vydra

- Given: a data folder whose project settings are in `project-settings.json`,
  written by an app from before YAML
- When: the app opens it — the sync at start, or the tick after switching
  to it
- Then: the same settings are written to `project-settings.yaml`, every key
  kept, and `project-settings.json` is removed
- and the next sync commits both as one change, "Convert project settings to
  YAML", and pushes it, so every teammate's app gets the YAML file
- and until then the JSON file is read as it is, and a save from the Project
  settings page converts it too
- and a JSON file that does not parse is left as it is for someone to fix by
  hand, and a JSON file beside a YAML one is not read
- and the data format goes to 4 at the same sync, so an app from before YAML,
  which reads only the JSON file, stops instead of making an empty one
  (data-format.feature.md)

[test: a project-settings.json from before YAML is converted to the same settings, and the JSON file removed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L97 ]
[test: the reload tick converts a teammate's project-settings.json and pushes it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L136 ]
[test: a save through the app converts a JSON file the tick has not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L129 ]
[test: a JSON file that does not parse is left for someone to fix, and a stray one beside the YAML is not read : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsWrite.test.ts#L115 ]
[test: project-settings.json converted to project-settings.yaml is one housekeeping entry : https://github.com/SpecDriven/specdriven-app/blob/main/tests/saveSummary.test.ts#L166 ]

## S10: Claude Code hooks are added to a code repo @v1 [proposed]

- Given: a code repository listed in Project settings whose folder exists,
  with an `origin` remote on GitHub
- Then: its row has a switch for each of two Claude Code hooks: **Look for
  missing specs when a session ends** and **Keep tests linked to specs**
- When: the user switches one on
- Then: the repo's `.claude/settings.json` gets the entries that run it, and
  `.claude/hooks/specdriven-hooks.mjs` the script they run, with the specs
  named relative to the code repo
- and both are the code repo's own files: once its team commits them they run
  in every teammate's Claude Code session, on Node or Bun, with the app or
  without it
- When: the user switches it off
- Then: its entries are removed, and the script with the last of them, leaving
  no empty file or folder behind
- and every other setting, hook and file in `.claude` keeps its content
- and a hook another version of the app wrote, or one that checks another data
  folder's specs, says so and offers **Update**
- and a settings file the app cannot read is left as it is, with the reason on
  the row, and a repo whose origin is not on GitHub is refused, since test
  links point there
- and the demo, the read-only site and a hosted worker change no hooks

[test: a hook switched on is a script and settings entries that run it, and both go when it is switched off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L53 ]
[test: the team's own settings, hooks and files are left as they are : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L79 ]
[test: a hook from another version or for another data folder says so, and switching it on again updates it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L100 ]
[test: a settings file that does not parse, and a repo that is not on GitHub, are refused untouched : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L118 ]
[test: the hooks route switches a hook in one of the project's code repos : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L131 ]
[test: each code repo's Claude Code hooks are switched on, off and brought up to date from its row : https://github.com/SpecDriven/specdriven-app/blob/main/tests/projectSettingsPage.test.tsx#L394 ]
[test: the checked-in script is built from the hooks as they are (bun scripts/build-hooks.ts) : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L159 ]
[test: the script runs on Node as it does on Bun : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L324 ]

## S11: A Claude Code session is asked for the specs its code is missing @v1 [proposed]

- Given: a code repo with **Look for missing specs when a session ends** on
- When: Claude stops, and the branch added exported functions or classes, HTTP
  routes or new files that no scenario describes
- Then: Claude is handed the list and asked to write the specs before it
  finishes, with the features each one may belong in and how specs are written
- and behaviour counts as described when a scenario links a test file that
  names it
- and code that was only changed or moved is not on the list
- and Claude may answer that something needs no spec: a session is asked about
  each item once, and later only about what is new since
- and Java, Kotlin, JavaScript, TypeScript, Python and Go are read
- and a session in a git worktree finds the same specs
- and nothing is said where the specs are not on the computer, or with
  `SPECDRIVEN_HOOKS=off`

[test: behaviour no scenario describes is handed back as specs to write, once a session : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L283 ]
[test: a session that adds nothing ends without a word : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L240 ]
[test: new behaviour is what each language offers the rest of the program, and the routes it serves : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L165 ]
[test: tests and sources are told apart by path, and built or hidden files are neither : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L180 ]
[test: a changed line that reads like a diff header is content : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L190 ]
[test: a worktree finds the specs beside the main checkout, and another repository is not looked at : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L302 ]
[test: the hooks are silent when switched off for a session, and where the specs are not checked out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L316 ]

## S12: A Claude Code session keeps the tests linked to the specs @v1 [proposed]

- Given: a code repo with **Keep tests linked to specs** on
- When: Claude edits a test file and a linked test moves, within the file or
  to another one
- Then: the link in the scenario is re-anchored to where the test is now
- When: Claude stops, and the branch added tests no scenario links to
- Then: Claude is handed the list and asked to link each from the scenario it
  verifies, or to say why it has none, once a session for each test
- and a link whose test was renamed or deleted is reported until it is fixed
- and links into other repositories are left alone

[test: a new test must be linked from a scenario before the session ends : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L248 ]
[test: links follow a test that moved, and one whose test is gone is reported : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L264 ]
[test: links into this repo are found on any ref, outside code, whatever the default branch is called : https://github.com/SpecDriven/specdriven-app/blob/main/tests/codeRepoHooks.test.ts#L197 ]
