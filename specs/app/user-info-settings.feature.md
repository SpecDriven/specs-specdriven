# User Info

**Created by:** vydra

**Updated by:** vydra

- lower left corner of the screen should show the current user
- by default this is the user on the OS
- User Menu will have user info, settings and plugins options
- in the desktop app, the User Menu also switches the GitHub account and logs out

The lower left corner of the sidebar shows a user chip: an avatar circle with
the user's initials and the user name, with the running app's version (e.g.
"v0.1.209") muted at the right of the name. The name is the GitHub account when
one is known — the GitHub CLI's account when that is the Git access, the
app's own sign-in under the token or the account sign-in, and none under git
on this computer — and falls back to the OS user otherwise; the server
reports both via `/api/state`.

- Clicking the chip opens the User Menu just above it, with "User info",
  "Settings" and "Plugins", and on every copy "What's new", the release
  notes (app/release-notes.feature.md). In the desktop and local app it also offers the
  "Switch account…" while signed in with a token, and "Log out" always.
  Log out forgets the app's GitHub token, closes the open folder and goes
  back to the first-run screen, where the user opens a folder or clones
  from GitHub with a token (ui/app-start.feature.md). It leaves the GitHub
  CLI alone: that is a Git access of its own, chosen in Settings. The
  menu has no "Sign in with token…": signing in is the first-run
  screen's, and Settings'. The hosted app keeps its own "Account &
  tokens" and "Sign out" (app/hosted-app.feature.md); the demo has neither.
- Settings and Plugins are pages, not dialogs: each takes the whole editor
  pane, the sidebar stays beside it, and each has its own url (`/settings`,
  `/plugins`), so Back leaves it and a reload or a shared link reopens it.
  A dialog was too small for them.
- Each page lists its sections on the left; picking one scrolls to it, and
  the list follows the scroll. The ✕ in the page header or ESC goes back to
  what was open before; each page links to the other.
- ESC or a click elsewhere closes the menu.
- "User info" opens a dialog showing the OS user, the signed-in GitHub
  account, and the name that authors the app's commits to the data
  repo — the GitHub identity when signed in
  (git-operations.feature.md), else the system git identity
  (user.name from git config, read in the data repo's
  folder — where the commits are made — so the repo's own config and an
  `includeIf "gitdir:…"` rule apply, not just the global one). The commit
  email is not shown. Missing
  values show "not set"; no GitHub account shows "not signed in".
- User info also names the settings file, `~/.specdriven/settings.yaml`,
  with "View settings file…": a wider, read-only dialog showing that file
  — always the home one — in readable form rather than YAML: grouped
  sections (Folders, Git & GitHub, Sync, Specs, Integrations, Agents,
  Plugins, Logging, Other) with the Settings page's labels, switches as
  On / Off, intervals in seconds, folders as lists written from `~`, and
  keys the app no longer reads marked "no longer used". The file holds no
  secrets — tokens are kept apart from it. The hosted app has no such row.
- Initials come from the identity name when set, otherwise from the OS
  user name.

## Git access

- Settings → Git & GitHub asks where git gets its GitHub credentials, as a
  "Git access" radio group: `Git on this computer`, `GitHub CLI (gh)`,
  `GitHub Personal Access Token`, or `GitHub account sign-in` — the last
  only while the "GitHub account" switch is on (below)
- Git on this computer is git as it is already set up here — its
  credential helper or SSH key. The app adds no credentials of its own, and
  nothing else has to be installed or signed in to
- None of the radios is marked as recommended. Without git installed the
  git on this computer radio is disabled and says the app's built-in git is
  used instead, with a personal access token; without gh installed the
  GitHub CLI's radio is disabled and points at cli.github.com
- With nothing chosen, git on this computer is the access wherever git is
  installed, else the personal access token. The GitHub CLI is never picked
  unasked, installed or not
- Under the radios is the chosen access's own panel: for git on this
  computer, a note that git runs as it is set up here, that git's
  `user.name` authors the commits and that the app holds no GitHub sign-in;
  the GitHub CLI's account (or that gh is signed out — run `gh auth login`,
  and `gh auth login --hostname <host>` for GitHub Enterprise); the token's
  paste form, who is signed in and "Sign out"; or the account sign-in's
  "Connect to GitHub" and device code
- The access picks the engine (git-operations.md): git on this computer
  runs system git and nothing more; the GitHub CLI runs the gh engine, with
  gh's credential helper for every host gh is logged in to, GitHub
  Enterprise ones too; the token and the account sign-in run system git, or
  the built-in engine where git is not installed. The engine is no longer a
  choice of its own in Settings
- The access is exclusive: with git on this computer or the GitHub CLI
  chosen, the app's own token is not used — for git, the user chip, commit
  authorship or the Issues tab — and with either app sign-in chosen, gh's
  account is not used. Under git on this computer no GitHub account is
  known: the chip shows the OS user, git's own identity authors the
  commits, and the Issues tab asks GitHub without a token, which reads
  public repositories only. A token the app holds is kept, for when the
  token is the access again
- A token pasted while git on this computer is the access — in Settings,
  or where a clone that failed asks for one — makes the personal access
  token the access: pasting it says what to sign in with. Under the GitHub
  CLI a pasted token changes nothing
- A clone, pull or push that fails for want of a credential names the way
  in the chosen access offers: for git on this computer, that git has no
  credentials for the repository — set them up for git, or add a personal
  access token in Settings; `gh auth login` for the GitHub CLI; adding a
  personal access token in Settings for the token; signing in with GitHub
  in Settings for the account sign-in
- A settings file from before git on this computer was an access keeps the
  access it ran on, written into it once, when the app first starts on it:
  the GitHub CLI where the file named no engine and gh is installed and
  signed in; the personal access token where the app holds one and the
  file was not on gh. Anything else ran as git on this computer does
  already. From then on a file that names no access means git on this
  computer
- Known limit: the app never edits the machine's git config, so a
  credential helper `gh auth setup-git` wrote there still answers for
  system git under the other accesses
- Known limit: the commit author on the gh engine is gh's github.com
  account, even for a GitHub Enterprise repo

## GitHub account behind a switch

- The browser and device-code sign-in are not ready yet, so they sit
  behind a "GitHub account" switch in Settings → Git & GitHub, off unless
  turned on (the `githubAccount` setting, absent meaning off)
- On, "GitHub account sign-in" joins the Git access radios; off, it is not
  offered, and an access left on it falls back to the personal access
  token until the switch comes back on
- The personal access token is not behind the switch; the user menu always
  offers "Log out", and "Switch account…" while signed in with a token
- The hosted app's "Account & tokens" is its own and is not behind the
  switch

## Signed commits

- Some repositories only take signed commits, and nobody has to tell the
  app which. It signs every commit it makes in a folder where git's own
  config signs (`commit.gpgsign`), where the newest commits on the remote
  are all signed and git has a signing key, and where the remote has
  refused a push for want of a signature
- A refused push is remembered in the settings file, as a GitHub url under
  `signedCommitRepos`; a url written there by hand — a repository, an
  owner or a whole host — counts the same. Settings → Git & GitHub has no
  list to fill in: "Signed commits" says whether the open folder's commits
  are signed, and what told the app so
- The app holds no key: such a commit is signed the way git on this
  computer signs one, with `user.signingkey` and `gpg.format` from its git
  config (GPG, SSH or X.509), and is authored by this computer's git user,
  whose key it is — not by the GitHub account the app otherwise commits as
- An SSH key locked with a passphrase needs it entered once in Settings;
  the app keeps it with its other secrets, never in the settings file. A
  key an ssh-agent holds needs none, and a GPG key's passphrase stays
  gpg-agent's to ask for
- No commit the app makes ever asks for a passphrase on the terminal the
  app was started from — signed by the app's rule or by a git setup it
  has not looked at yet — and none may take
  longer than two minutes: a commit left waiting would hold every later
  save in the folder, and a switch to another folder, behind it. The
  passphrase kept in Settings unlocks the key for those commits too
- The built-in JavaScript git cannot sign, so it refuses to commit to a
  repository known to take only signed commits — one `signedCommitRepos`
  covers; the hosted app and the demo sign nothing
- Known limit: the passphrase reaches ssh-keygen through a shell script,
  which has not been tried on Windows

## S1: open Plugins @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user picks "Plugins" from the user menu, presses `g p` or
  picks Plugins in the command palette
- Then: the Plugins page takes the editor pane at `/plugins`, with the
  plugins that are on in their sidebar order, the ones switched off, the
  plugin folders and the marketplaces (app/plugins.feature.md)
- and Settings is no longer where the plugins are managed

[test: Settings and Plugins have urls that resolve back to them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/route.test.ts#L298 ]

## S2: open Settings @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user picks "Settings" from the user menu or presses `⌘,`
- Then: the Settings page takes the editor pane at `/settings`, its
  sections — General, Git & GitHub, Sync, Specs, Project management,
  Workflow — listed on the left
- and every control saves itself the moment it changes, as it did in the
  dialog
- and the ✕ or ESC goes back to the page that was open before

[test: Settings and Plugins have urls that resolve back to them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/route.test.ts#L298 ]
[test: anything else is not an app page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/route.test.ts#L325 ]

## S3: open the user menu @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user clicks the chip
- Then: a menu appears with "User info", "Settings" and "Plugins", and in
  the desktop app "Log out" (and "Switch account…" while signed in)
- and ESC or clicking anywhere else closes it

## S4: see the current user @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the app is open and no GitHub account is known
- Then: the lower left corner shows the OS user behind a small avatar chip

## S5: see the GitHub account @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: a GitHub account is known
- Then: the chip shows that login instead of the OS user

## S6: sign in from settings @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user clicks "Sign in with GitHub" in Settings
- Then: the page shows the one-time code and a link to
  github.com/login/device
- and once the user authorizes there, the page shows
  "Signed in as <login>"

## S7: switch account with a token from the user menu @v1 [proposed]

- When: the user picks "Switch account…" from the user menu, offered
  while signed in with a token
- Then: a dialog asks for the GitHub host — github.com unless changed, a
  GitHub Enterprise host otherwise — and a personal access token
- and signed in already, it names the account the token would replace
- and once the host's /user accepts the token, the dialog closes and the
  chip shows the new login
- and a token the host rejects shows "GitHub did not accept this token —
  check it and its expiry" and keeps the previous sign-in
  (ui/app-start.feature.md "a rejected token is not kept")

[test: signed out, a modal dialog with the host and token fields : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tokenSignInDialog.test.tsx#L14 ]
[test: signed in, it names the account the token would replace : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tokenSignInDialog.test.tsx#L27 ]

## S8: sign out of the token in Settings @v1 [proposed]

- When: the user clicks "Sign out" under the personal access token in
  Settings → Git & GitHub — offered while the app is signed in
- Then: the app forgets its GitHub token
- and the chip shows the OS user again, unless the GitHub CLI is the Git
  access
- and the GitHub CLI is left alone: nothing about it changes

[test: sign out clears the app's token and leaves the GitHub CLI alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signOut.test.ts#L74 ]

## S9: the GitHub CLI is a Git access of its own @v1 [proposed]

- Given: the GitHub CLI is installed and signed in on this computer
- When: the GitHub CLI is picked as the Git access
- Then: gh's account is the one in use — the chip, commit authorship and
  the Issues tab's requests
- and the app's own token, if one was pasted, is not used
- and picking the personal access token instead leaves gh's account out

[test: with the GitHub CLI as the Git access, gh's account is the one in use : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signOut.test.ts#L61 ]
[test: the app's own token is not used while the GitHub CLI is the Git access : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signOut.test.ts#L69 ]

## S10: view user info @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user picks "User info" from the menu
- Then: a dialog shows the OS user, the GitHub account, and the name used
  for commits to the data repo, without the commit email

[test: signed out, the identity is git's as resolved in the data repo, not the app's folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/user.test.ts#L60 ]

## S11: with the GitHub account switch off, the account sign-in is not offered @v1 [proposed]

- Given: the "GitHub account" switch in Settings is off, as it is by
  default
- When: the user opens Settings → Git & GitHub
- Then: the Git access radios offer git on this computer, the GitHub CLI
  and the personal access token, and no "GitHub account sign-in"
- and the user menu offers "Log out" (and "Switch account…" once signed
  in with a token)
- and turning the switch on adds "GitHub account sign-in" as the last
  radio; turning it off again while that is chosen falls back to the token

[test: the GitHub account setting is off by default and round-trips through the settings file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/githubAccountSetting.test.ts#L47 ]
[test: signed out, it asks for a token, not as an alternative : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tokenSignInDialog.test.tsx#L45 ]
[test: with the GitHub account switch on, the account sign-in is the last radio : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccessChoice.test.tsx#L29 ]
[test: the GitHub account access needs its switch on, and falls back to the token when it goes off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L240 ]

## S12: pick the Git access @v1 [proposed]

- Given: the user opens Settings → Git & GitHub
- Then: "Git access" offers radios for git on this computer, the GitHub
  CLI (gh) and the GitHub Personal Access Token, none marked as recommended
- and with nothing chosen, git on this computer is selected, with gh
  installed too
- and without gh installed its radio is disabled and points at
  cli.github.com
- and without git installed the git on this computer radio is disabled and
  names the built-in git, and the token is selected
- When: the user picks a radio
- Then: the app uses that access from the next git operation on — system
  git with its own credentials for git on this computer, the gh engine for
  the GitHub CLI, system git (or the built-in engine without git) for the
  token
- and a failed sign-in names the way in that access offers
- and with the GitHub CLI, a github.com repository is cloned from
  github.com even when gh's default host is a GitHub Enterprise one

[test: git on this computer, the GitHub CLI and the token are radios, and none is recommended : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccessChoice.test.tsx#L14 ]
[test: without gh installed its radio is disabled and says where to get it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccessChoice.test.tsx#L39 ]
[test: without git installed the git on this computer radio is disabled and names the built-in git : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccessChoice.test.tsx#L49 ]
[test: the radios show git on this computer by default where git is installed, else the token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccessChoice.test.tsx#L60 ]
[test: with gh installed and nothing chosen, git on this computer is the Git access : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L85 ]
[test: picking a Git access sets the engine it runs on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L97 ]
[test: the default engine is system git, never the GitHub CLI unasked; the setting overrides it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitEngine.test.ts#L67 ]
[test: git on this computer is refused where git is not installed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L119 ]
[test: a failed sign-in names the way in the chosen Git access offers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L259 ]
[test: gh's credentials answer for every host it is logged in to, GitHub Enterprise too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitEngine.test.ts#L101 ]
[test: the gh engine names github.com in the clone, whatever gh's default host is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitEngine.test.ts#L126 ]

## S13: view the settings file @v1 [proposed]

- When: the user opens "User info" from the user menu and clicks "View
  settings file…"
- Then: a dialog shows the path ~/.specdriven/settings.yaml and the
  file's contents as labelled sections, not YAML — switches On or Off,
  intervals in seconds, engines and accesses in words, recent folders as a
  list written from ~
- and keys the app no longer reads are marked "no longer used"
- and it is the home file even when a project settings file is the one in
  effect; the dialog then names that file
- and without a home file the dialog says there is none yet
- and nothing in the dialog changes a setting
- and "Copy contents" copies what the dialog shows to the clipboard as
  plain text — the same labels and values, sections as headings, nested
  values indented — not the YAML

[test: shows ~/.specdriven/settings.yaml as labelled sections, not YAML : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileDialog.test.tsx#L24 ]
[test: switches read On and Off, intervals in seconds, engines and accesses in words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L23 ]
[test: recent folders are a list of paths from ~ with their kind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L66 ]
[test: a key the app no longer reads is marked deprecated : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L99 ]
[test: shows the home file even when a project settings file is the one in effect : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L52 ]
[test: without the file, it says there is none yet : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileDialog.test.tsx#L47 ]
[test: names the file the app reads when a project settings file is in effect : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileDialog.test.tsx#L55 ]
[test: a file that is not YAML says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileDialog.test.tsx#L62 ]
[test: reads the home settings file as written, without upgrading it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L41 ]
[test: with no home file it says so, and does not fall back to the project file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L62 ]
[test: a file that is not YAML is reported, not thrown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L70 ]
[test: is a GET route : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L79 ]
[test: answers with the home file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L84 ]
[test: the hosted app refuses it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileRoute.test.ts#L94 ]
[test: known keys land in their section under the Settings page's label, sections in the app's order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L13 ]
[test: an autosync frequency of 0 reads Off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L50 ]
[test: the plugin profile names each folder's enabled plugins on one line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L82 ]
[test: an unknown key lands under Other with a readable label, nested objects as rows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L105 ]
[test: plugin settings keep each plugin's id as its label : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L120 ]
[test: an empty file has no sections : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L134 ]
[test: tildePath writes paths under home from ~ : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L140 ]
[test: humanizeKey turns camelCase into words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L146 ]
[test: offers Copy contents beside Close : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileDialog.test.tsx#L40 ]
[test: copies the view as plain text, sections as headings and nested rows indented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/settingsFileView.test.ts#L153 ]
[test: the file view shows the home file as written and says when it is not a settings object : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/settings.test.ts#L113 ]

## S14: log out from the user menu @v1 [proposed]

- Given: the desktop or local app, with a folder open
- When: the user picks "Log out" from the user menu
- Then: what was saved is synced first, and then the app forgets its
  GitHub token
- and the open folder — a specifications folder or a code repository —
  is closed, so the app shows the first-run screen: "Open a folder on this
  computer" or "Clone from GitHub" with a personal access token
  (ui/app-start.feature.md "first run offers a folder or a clone")
- and a reload shows the first-run screen too
- and the recent folders stay listed, and nothing on disk is removed
- and the GitHub CLI is left alone: nothing about it changes
- and the user menu has no "Sign in with token…"

[test: signed out, the user menu offers Log out and no token sign-in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/accountMenu.test.ts#L7 ]
[test: signed in, it offers Switch account and Log out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/accountMenu.test.ts#L11 ]
[test: the hosted app and the demo offer neither : https://github.com/SpecDriven/specdriven-app/blob/main/tests/accountMenu.test.ts#L15 ]
[test: log out clears the app's token and closes the open folder, keeping the folder lists : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signOut.test.ts#L92 ]
[test: log out closes an open code repository too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signOut.test.ts#L112 ]

## S15: the app finds out where commits are signed @v1 [proposed]

- Given: a data repo nobody has told the app anything about
- When: git's own config signs there — `commit.gpgsign` is true in the
  repository's config, the user's, or one an `includeIf` rule brings in
- Then: the app signs the commits it makes there
- and it does the same where the newest five commits on the branch's
  upstream are all signed and git has a `user.signingkey` for the folder;
  with one unsigned commit among them, or no key on this computer, it
  does not — someone without a key can still save where others sign
- and it does the same for a repository a url under `signedCommitRepos`
  in the settings file covers: a repository, an owner (every repository
  of that owner) or a host (every repository on it), kept as
  `https://github.com/owner/repo` whichever way it was written; something
  that is not a url — a folder, a bare `owner/repo` — is refused
- and git is asked about a folder at most once a minute
- and Settings → Git & GitHub → "Signed commits" asks for no url: it says
  whether the open folder's commits are signed, and which of these told
  the app so
- and with none of them, no commit is signed

[test: where git's own config signs, the app signs too, as this computer's git user : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L275 ]
[test: where the newest commits on the remote are all signed, the app signs too — on a computer that has a key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L317 ]
[test: a log is signed when every commit in it carries a signature, and there is one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L305 ]
[test: what git said about a folder stands for a while, rather than being asked at every commit : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L290 ]
[test: with nothing listed, and nothing in git to say so, no commit is signed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L266 ]
[test: Settings is told why the open folder's commits are signed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L534 ]
[test: a listed url names a repository, an owner or a host, in any form it is written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L212 ]
[test: a folder, a bare owner/repo and anything else that names no host is not a url : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L229 ]
[test: the list is kept as written urls, each once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L235 ]
[test: a remote is signed when a listed url covers its repository, its owner or its host : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L249 ]
[test: the signed-commit urls round-trip through the settings file, and take effect at once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L552 ]
[test: an entry that is not a url is refused, and the list stays as it was : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L571 ]
[test: the section asks for no url, and says whether the open folder's commits are signed and why : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommitsSettings.test.tsx#L17 ]
[test: the status line names what told the app, and says so when nothing did : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommitsSettings.test.tsx#L32 ]

## S16: a commit is signed where commits are signed @v1 [proposed]

- Given: a data repo whose commits are signed (S15)
- and git on this computer set up to sign: `user.signingkey`, and
  `gpg.format` for an SSH or X.509 key
- When: the app commits to it — an autosaved edit, a publish, a rename, a
  delete, or the merge of a pull
- Then: the commit is signed with that key
- and its author is this computer's git user, not the GitHub account:
  GitHub verifies a signature only for the email its key was made for.
  User info names that author
- and a commit anywhere else is made as before — unsigned, and authored
  by the GitHub account
- and the app keeps no key, and writes nothing into git's config

[test: a commit to a listed repository is signed, and authored by this computer's git user : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L582 ]
[test: a commit to a repository that is not listed is left unsigned, authored by the GitHub account : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L595 ]
[test: the sync's own commit and the merge of a pull are signed too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L607 ]
[test: User info names this computer's git user as the commit author of a listed data repo : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L679 ]
[test: only the git commands that can make a commit are told to sign : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L788 ]

## S17: the built-in git refuses to commit where commits are signed @v1 [proposed]

- Given: the built-in JavaScript git is the engine — no git is installed
- and the data repo is covered by `signedCommitRepos` — written there, or
  remembered from a refused push (S20)
- When: the app would commit to it
- Then: nothing is committed, and the reason says that the built-in git
  cannot sign and to install git
- and what was saved stays in the folder, to be committed once an engine
  that signs is in use

[test: the built-in git cannot sign, so it refuses a commit to a listed repository : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L656 ]

## S18: keep the SSH signing key's passphrase @v1 [proposed]

- Given: an SSH signing key that is locked with a passphrase, and that no
  ssh-agent holds
- When: the user enters the passphrase under "Signed commits" in Settings
  and clicks "Save passphrase"
- Then: it is first tried on the key git signs with; one that does not
  unlock it is refused, and none is kept
- and one that does is kept on this computer, apart from the settings
  file, and is never shown or sent back: Settings only says that a
  passphrase is kept
- and from then on the app's signed commits are made with that key, the
  passphrase handed to ssh-keygen for the length of that one command
- and "Remove" forgets it
- and with no key file to try it on, it is kept unchecked, and Settings
  says so
- and while none is kept, an askpass program of the user's own
  (`SSH_ASKPASS`) is left to answer ssh-keygen
- and a passphrase saved or removed by another copy of the app on this
  computer — the desktop app beside a development server — holds here
  from the next commit, without a restart

[test: a commit is signed with a passphrase-protected key once its passphrase is kept in Settings : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L698 ]
[test: a passphrase that does not unlock the signing key is refused, and none is kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L723 ]
[test: the passphrase is kept apart from the settings file, never sent back, and removed on request : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L736 ]
[test: a passphrase is one non-empty line; with no key to try it on, it is kept unchecked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L755 ]
[test: the passphrase field is a password field, and a kept passphrase is named, not shown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommitsSettings.test.tsx#L44 ]
[test: ssh-keygen is answered with the kept passphrase, else by the user's own askpass, and never on the terminal : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L809 ]
[test: a passphrase saved by another copy of the app is found without a restart : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L889 ]
[test: saving a passphrase reports what the server said, and removing one asks the server to forget it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommitsSettings.test.tsx#L61 ]

## S19: a commit that cannot be signed is shown @v1 [proposed]

- Given: a data repo whose commits are signed (S15)
- and git cannot sign there — no signing key, or a locked one with no
  passphrase kept
- When: a sync tries to commit an edit
- Then: the commit fails at once, rather than wait for a passphrase nobody
  is there to type
- and the edit stays saved in the folder
- and the Sync button and a toast say why, as they do for a push that
  fails (ui/ui.feature.md "A push that fails is shown"), with a way into
  Settings; for a locked key they say to enter its passphrase there
- and both clear once a sync commits
- and a signing program that never answers — a GPG prompt nobody sees —
  is stopped after two minutes, and the commit fails the same way
- and so a save, a sync or a switch to another folder never waits on a
  passphrase prompt in the terminal the app was started from

[test: a commit that cannot be signed fails, saying where git looks for the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L638 ]
[test: a sync whose commit cannot be signed tells the page why, until one is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L769 ]
[test: a failed signature names its fix, a locked key's passphrase or else where git looks for the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L798 ]
[test: a signing program that never answers is stopped, and the commit fails : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L837 ]
[test: a commit git signs by its own config, off the list, fails at once on a locked key instead of waiting : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L865 ]

## S20: a push refused for want of a signature is remembered, and what waited is signed @v1 [proposed]

- Given: a data repo with commits waiting to be pushed, none of them
  signed
- and a remote that only takes signed commits — a GitHub branch rule
- When: a push is refused with the host's "Commits must have verified
  signatures"
- Then: the repository's url joins `signedCommitRepos` in the settings
  file, and the app signs its commits there from then on (S15)
- and the commits that were waiting are made again, signed — the same
  content, message, author and author date, committed by this computer's
  git user — and pushed at once
- and nothing else in the folder changes: what is saved but not yet
  committed stays as it was, and no commit the remote already holds is
  made again
- and until that push goes through, the Sync button and the toast show
  git's words, and that the host must know the key as a signing key of
  this computer's git user
- and where the waiting commits cannot be signed — no key, a locked one —
  the branch does not move and the push problem stands
- and a push refused again although everything waiting is signed — the
  host does not know the key — makes no commit again
- and a remote that is a folder on this computer, with no url to keep, is
  remembered for as long as the app runs
- and the built-in JavaScript git signs nothing: the repository is
  remembered, and it refuses to commit there from then on (S17)

[test: a push refused for want of a signature is remembered, and the waiting commits are signed and pushed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L463 ]
[test: where the waiting commits cannot be signed, the push problem stands and the branch has not moved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L509 ]
[test: a repository that refused unsigned commits is remembered once, by its url, and a remote without one for as long as the app runs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L416 ]
[test: only commits the remote lacks are signed again, and only while one of them is unsigned : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L440 ]
[test: a refused push is recognized by the host's words about signatures : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L384 ]
[test: a commit object is read for what making it again needs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/signedCommits.test.ts#L400 ]

## S21: git on this computer is a Git access of its own @v1 [proposed]

- Given: git is installed, and the app holds a token pasted earlier
- When: git on this computer is the Git access
- Then: git runs as it is set up on this computer — the app adds no
  credential and no commit author
- and no GitHub account is known: the chip shows the OS user, commits are
  authored by git's own identity, and the Issues tab's requests carry no
  token
- and the token is kept: picking the personal access token puts it back in
  use

[test: the app's own token is not used while git on this computer is the Git access : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L129 ]

## S22: a token pasted under git on this computer becomes the Git access @v1 [proposed]

- Given: git on this computer is the Git access
- When: the user pastes a token that GitHub accepts
- Then: the personal access token is the Git access from then on, and the
  settings file says so
- and a token GitHub turns down changes nothing
- and with the GitHub CLI as the Git access, a pasted token does not
  change the access

[test: a token pasted while git on this computer is the Git access becomes the access : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L149 ]

## S23: an older settings file keeps the Git access it ran on @v1 [proposed]

- Given: a settings file from before git on this computer was a Git access
- When: the app first starts on it
- Then: where the file named no engine and gh is installed and signed in,
  the file says the GitHub CLI from then on
- and where the app holds a token and the file was not on gh, it says the
  personal access token
- and with gh signed out and no token in use, nothing is written: the file
  gets git on this computer, which is how it ran already
- and a settings file this app wrote is left as it is — nothing picks gh
  unasked

[test: an older settings file that ran on the GitHub CLI keeps it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L198 ]
[test: an older settings file whose app holds a token keeps the token : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L209 ]
[test: an older settings file with gh signed out and no token gets git on this computer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L218 ]
[test: a settings file this app wrote is not settled again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/gitAccess.test.ts#L233 ]
