# Coding agent pane

**Created by:** vydra

**Updated by:** vydra

## S1: A Claude turn fails fast when the API proxy does not answer @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a Claude session whose API goes through a proxy — the server
  picked for Claude Code in Settings → AI, else ANTHROPIC_BASE_URL from the
  environment or Claude Code's settings files — that does not answer
- When: the user sends a message and nothing comes back from the API within
  the wait — 15 seconds, or the wait Settings → Claude kept before
  agent-claude 2.0.0
- Then: the pane stops that try, says it is trying again, and sends the same
  message again after a pause — 2 seconds, then 4 — until the API has been
  asked three times; a request Claude Code retried on its own counts as a try
- and when the third try gets no answer either, the pane stops the turn and
  shows an error naming the proxy's address and the number of tries, instead
  of a spinner for the minutes Claude Code would keep retrying
- and a try that gets an answer runs on as the turn; the tries the pane gave
  up on leave no result of their own in the pane
- and Stop during the pause between tries ends the turn with nothing sent
  again
- and any streamed event counts as an answer, the API's keepalive pings
  included; Claude Code's own retries do not
- and the session stays up, so the message can be sent again once the proxy
  is back
- and a wait of 0 turns the limit off; a session that talks to the API
  directly is never held to it

[test: a Claude turn behind a proxy that does not answer is stopped after the wait : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1243 ]
[test: a Claude turn whose request the proxy leaves unanswered is sent again, three tries in all : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1275 ]
[test: a Claude turn whose second try gets an answer runs on : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1314 ]
[test: Claude Code's own retries count toward the three tries : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1337 ]
[test: Stop while the pane waits to try again ends the turn, with nothing sent again : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1357 ]
[test: a prompt a session starts with is tried again the same way : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1387 ]
[test: a Claude turn whose API answers in time is left to run : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1405 ]
[test: a Claude turn without a proxy, or with no limit set, has no wait : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1418 ]
[test: the first-response wait is 15 seconds, or what was kept before 2.0.0; nothing sets it now : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1429 ]

## S2: The agent pane starts Claude in Auto mode @v1 [published]

**Created by:** vydra

**Updated by:** vydra

- Given: the coding agent pane, with the Claude agent chosen
- When: a new session starts without the user picking a mode
- Then: it starts in Auto, where Claude handles permission decisions; the
  SDK's "default" is shown as Manual
- and Codex starts in Manual (its "auto" is the same policy), and pi has no
  permission gate

[test: the mode menu numbers every mode and badges the agent's default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L724 ]

## S3: The folder chip switches the folder the agent works in @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the folder chip in the bar under the pane's message box, marked
  with a ▾
- When: the user opens it
- Then: it lists the code repo, the data repo, the folders earlier sessions
  used, and "Other folder…" (a path prompt, with Browse… where the platform
  has a native chooser)
- and a running agent cannot move, so picking another folder starts a new
  session there with the same agent, mode, model and effort; the old session
  keeps its tab
- and on the new-session screen the same chip picks the folder the session
  will start in
- and the data repo is offered by its absolute path, though settings may
  name it relative to the app

[test: the folder menu offers the code repo, the data repo, then folders sessions used : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L685 ]
[test: GET /api/state names the open folder's absolute path, though settings name it relative to the app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/recentFolders.test.ts#L165 ]

## S4: The mode menu describes each mode @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the pane's permission mode control
- When: the user opens it
- Then: a "Mode" heading sits over one numbered item per mode, each with a
  description under it, and a "Default" badge on the mode a new session
  starts in
- and pressing a number key (1–5) chooses that mode directly

[test: the mode menu numbers every mode and badges the agent's default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L724 ]

## S5: The server runs a chat in the folder the pane picked @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: POST /api/agent/chat with an absolute `cwd`
- When: the session starts
- Then: that folder stands in for the code repo, so the data repo still rides
  along as an additional directory (unless it is the folder itself)
- and a `cwd` that is not absolute, or names a folder that does not exist, is
  refused with an error

[test: a folder the pane picks is where the chat works, over the code repo : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L875 ]

## S6: The composer bar picks the folder, model, effort and mode @v1 [proposed]

- Given: the coding agent pane, with a session or on the new-session screen
- Then: the message box holds a bar under the text, as in Claude Desktop:
  the folder on the left; the model chip and the permission mode on the
  right; Send at the end
- and the bar is always one row: a narrow pane shortens the folder's name
  and drops the chips' chevrons rather than wrapping, the model and the
  mode keep their names whole until the folder's is down to a few letters,
  and the pane is never narrower than 420px ("Footer cmponents" has the
  order in which things give way)
- and the model chip shows the agent's icon, the model's name and, after
  it, the effort (left off while the agent decides it); it opens one picker
  for the agent, the model and the effort, since the effort levels depend
  on the model and the models on the agent
- and on the new-session screen, when more than one agent can start, the
  picker's first row is an icon per agent: Claude's, OpenAI's for Codex,
  OpenCode's and Pi's own marks, and a robot for any other agent; the
  picked one sits on a filled box with a rule under it; hovering or
  focusing an icon shows the agent's name over its description; picking
  one swaps the models and the levels under it and puts the mode back to
  that agent's default, and writes nothing; a running session has no such
  row, its agent being fixed
- and the picker lists the models the agent offers, by display name with a
  line about each (left off when it only repeats the name), the one the
  session runs on checked and the one new sessions start on badged
  "Default"; a session that reports the full id of an alias still finds its
  row
- and a list of up to nine models picks by its number keys; a longer one
  has a search field instead, focused as the picker opens, that keeps the
  models holding every word typed in their name or their id; Enter there
  picks the first one left, Down goes into the list
- and the picker lists what the agent offers now, not what it offered when
  the window opened: the pane loads the list again once it is a minute old
  and as the picker opens, so an agent whose sign-in gains or loses a model
  is followed without switching its plugin off and on
- and under the models is a row of effort buttons: "Default" (the agent
  decides) and each level the chosen model takes — Low, Medium, High, Extra
  high, Max — each explained in its tooltip; the row is left out for a
  model that takes none
- and picking a model keeps the picker open, so the effort can be picked
  for it; picking an effort, ESC or a click outside closes it
- and picking a model or effort in a running session switches it from the
  next request on, notes nothing in the transcript, and makes it what the
  agent's new sessions start on
- and an agent that cannot switch models in a running session offers only
  the effort there, one that offers neither shows the model it reports as
  plain text, and one with no permission gate says "No permission gate"
  where the mode would be
- and the header keeps the sessions menu, the status dot, the billing chip,
  Stop and close

[test: the pane stays between its minimum and 60% of the window : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L471 ]
[test: one chip names the agent by its icon, the model and the effort, and opens one picker for all three : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L185 ]
[test: each agent is an icon named by its label, and its tooltip gives the name and what the agent is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L216 ]
[test: an agent's mark is drawn in the text colour, hidden from assistive tech : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L244 ]
[test: picking another agent swaps the models and the effort levels under it, and the session it starts : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L261 ]
[test: picking a model keeps the picker open with that model's effort levels, and picking an effort closes it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L281 ]
[test: a short list picks a model by its number, and the arrows move through the models and the levels : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L308 ]
[test: a list of nine models still picks by number, and a tenth brings the search field : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L333 ]
[test: a long list gets a search field where typing narrows it, Enter picks the first match and digits are text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L357 ]
[test: a running session picks only its model and effort, switching the session itself : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L391 ]
[test: an agent that cannot switch models in a session still picks its effort, and one with nothing to pick is plain text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelPicker.test.tsx#L410 ]
[test: the model list holds the agent's models, the running one checked and the default badged : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L777 ]
[test: a model off the list still shows, and with no default the agent's own leads the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L805 ]
[test: a model's description that only repeats its name is left off, as a proxy's rows carry it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L814 ]
[test: a search keeps the models that hold every word typed, in the name or the value : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L825 ]
[test: the effort row offers the levels the model takes, after the agent's own default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L835 ]
[test: the pane's model list is loaded again once it has gone stale, and readers at once share the load : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelRefresh.test.tsx#L83 ]
[test: the pane's model list is loaded again when the model picker opens, and it lists what came back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentModelRefresh.test.tsx#L112 ]
[test: the pane switches a running session's model and effort, and the pick becomes the agent's default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L298 ]
[test: an agent's choices and defaults are listed for the pane and kept through the provider : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L339 ]

## S7: A new session starts from the message box @v1 [proposed]

- Given: the pane with no session open, or the + at the end of the session
  tabs
- Then: it shows a message box with the bar under it — the folder, the
  model chip (where the agent is picked when more than one can start, with
  the model and the effort) and the mode — and no form to fill in
- When: the user sends the first message
- Then: a session starts with that message as its first turn, in the folder,
  on the model and effort and in the mode the bar shows, named after the
  first line of the message
- and a model or effort picked here becomes what the agent's sessions start
  on, as a pick in a running session does
- and POST /api/agent/chat takes the `model` and `effort`; a model with
  spaces or an effort that is no level is refused, and an agent with no
  effort setting is never handed one

[test: a new session starts from the message box, with the folder and mode in its bar : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L858 ]
[test: a session is named after the first line of its first message : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L852 ]
[test: a session starts on the model and effort the pane picked, and refuses ones that are none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L275 ]

## S8: Paste an image into the message @v1 [proposed]

- Given: the coding agent pane, with a session or on the new-session screen,
  and an agent that reads images (Claude, Codex and Pi do)
- When: the user pastes an image into the message box — a screenshot, or an
  image copied in a browser
- Then: it shows as a thumbnail above the text, with a button to remove it;
  up to 10 go with one message
- and the message may be the images alone, with no text
- and Send hands the agent the images with the text: Claude gets image
  blocks before the text, Codex `localImage` items, Pi the images of its
  `prompt` command
- and the app keeps each image in the session's own folder beside its
  record (never the data repo), and the message's bubble in the transcript
  shows it; a click opens it full size over the pane, a click or Escape
  closes it
- and a paste that also carries plain text — a copy from a spreadsheet, a
  word processor or Finder — pastes the text, not the picture beside it
- and an image that is not a PNG, JPEG, GIF or WebP, or is over 3.75 MB, is
  scaled down and re-encoded in the browser until it fits (the Claude API
  refuses one whose base64 is over 5 MB)
- and an agent that reads no images refuses the paste by name, and the
  server refuses images for it with a 409; images that are not images, too
  many or too big are a 400 (413 for the size)
- and the demo's simulated Claude takes a pasted image and says it cannot
  look at it

[test: a paste's image files are taken, unless it also carries text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentImagePaste.test.tsx#L87 ]
[test: an image goes as it is when its type and size fit, else it is scaled to fit : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentImagePaste.test.tsx#L100 ]
[test: a pasted image shows as a thumbnail, can be removed, and is sent with the first message : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentImagePaste.test.tsx#L146 ]
[test: an agent that reads no images refuses the paste by name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentImagePaste.test.tsx#L221 ]
[test: images pasted into a message reach the provider, are kept in the session's folder and served back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L850 ]
[test: a session started with pasted images hands them to the provider with its first turn : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L890 ]
[test: pasted images are refused for an agent that reads none, and when they are not images, too many or too big : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L906 ]
[test: a pasted image gets a reply that says the simulation cannot look at it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demoAgent.test.ts#L399 ]
[test: pasted images go to Claude as image blocks before the text, and images alone carry no text block : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L644 ]
[test: pasted images go to Codex as localImage items, read from the copies the app keeps : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/codexChat.test.ts#L682 ]
[test: pasted images go to pi with its prompt command, as its image items : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-pi/test/piChat.test.ts#L476 ]

## S9: A session can run in its own git worktree @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the new-session screen of the coding agent pane, with a folder in
  a git repo picked in the bar
- When: the user ticks Worktree beside the folder, as in Claude Desktop, and
  sends the first message
- Then: the session gets a git worktree of its own — a new branch
  `specdriven/<session name>-<id>` off the branch the folder has checked
  out — and the agent works there instead of in the folder, so its edits
  never touch the user's checkout and two sessions never share one
- and where the repo has an `origin`, the session starts from up-to-date
  code on origin's default branch (the one origin's HEAD names — asked of
  origin when no clone recorded it — else `main`, else `master`; see "A
  coding session is told the repository's default branch"): before the
  worktree branches off it the app fetches origin, switches a folder on
  another branch or a detached HEAD to main (making main from origin's when
  there is no local copy yet), and fast-forwards a main that fell behind —
  `git switch main` and `git pull`, done for the user — leaving untracked
  files, and uncommitted changes on main, as they are; a notice says when
  the folder was switched, and from which branch
- and what would lose or carry work refuses the session with a 409 that
  says what to do, and nothing is made or switched: uncommitted changes to
  tracked files while another branch is checked out (they would ride along
  onto main), a detached HEAD whose commits are on no branch, a main with
  commits origin does not have, or a switch or fast-forward git refuses —
  the app never rebases or resets the user's checkout; the box's tooltip
  names the branch sessions start from, and says the folder will be
  switched to it when it is not on it
- and with origin out of reach the session still starts, from main as last
  fetched, and a notice that stays on screen says so, as does the session
  popover; a worktree session shows no "Start from up-to-date source"
  dialog, since the app has made sure itself
- and the specifications folder is left as it stands — the app keeps it
  level with its remote itself — as is a repo with no `origin`, whose
  sessions branch off whatever is checked out
- and this works for every agent (Claude, Codex, Pi, any agent plugin): the
  app makes the worktree and hands the agent its path as the folder to work
  in, and a folder deep inside the repo keeps its place inside the worktree
- and worktrees live under the settings folder (`~/.specdriven/worktrees/
  <repo>/<name>`), outside every repo, so neither the repo's own tools nor
  the app's data-folder watcher see them
- and the box remembers the last pick; it is greyed out, with the reason in
  its tooltip, for a folder that is not in a git repo, a repo with no commit
  yet, or when git is not on PATH, and POST /api/agent/chat refuses
  `worktree: true` there with a 400; a tight bar shows the box with a branch
  icon in place of the word
- and a worktree session's bar shows the folder it was started in and the
  branch it works on; picking another folder starts the new session in a
  worktree too, where that folder can have one
- and ending the session removes its worktree when nothing in it is
  uncommitted, and keeps it — saying where — when something is; the branch
  and every commit on it always stay
- and a worktree whose agent cannot start is removed again with its branch

[test: a session started with a worktree works in one of its own, on a new branch off the folder's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L108 ]
[test: a folder inside the repo keeps its place inside the worktree, and two sessions never share one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L132 ]
[test: a worktree of the data repo has no second folder beside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L144 ]
[test: a folder that cannot have a worktree is refused, and nothing is left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L154 ]
[test: a worktree whose agent cannot start goes again, branch and all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L179 ]
[test: closing a session removes its worktree when nothing is uncommitted, keeps it otherwise, and keeps the branch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L187 ]
[test: the pane asks whether a folder can have a worktree, and on which branch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L221 ]
[test: a session name becomes a branch-safe slug : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L233 ]
[test: a worktree session starts from main level with origin, and a main that fell behind is fast-forwarded first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L269 ]
[test: a folder on another branch is switched to main and brought level with origin before the worktree branches off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L292 ]
[test: a detached HEAD whose commit is on a branch is switched to main; a main with no local copy yet is made from origin's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L316 ]
[test: what switching would lose or carry, and a main with commits origin lacks, is refused with nothing left behind : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L330 ]
[test: a main that cannot be fast-forwarded over uncommitted changes is refused, and the changes stay : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L437 ]
[test: with origin out of reach the worktree starts from main as last fetched, and says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L452 ]
[test: the specifications folder, which the app keeps level itself, is neither fetched nor moved : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L467 ]
[test: the pane learns which branch a worktree session has to start from : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L482 ]
[test: the Worktree box offers a worktree for a repo, remembers the pick, and the first message asks for one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L162 ]
[test: a folder that is no repo greys the box out, and the remembered pick is not sent there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L185 ]
[test: a worktree session shows the folder it was started in and its branch, and closing it says a kept worktree's place : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L208 ]
[test: a worktree session on the code repo starts with no source dialog, and says when origin was out of reach : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L280 ]
[test: the Worktree box says which branch the session starts from, and when the folder is not on it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L336 ]

## S10: A worktree session opens in a Ghostty shell @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: Settings → Workflow → "Open worktrees in Ghostty" is on, Ghostty is
  installed where the app runs, and the coding agent pane shows a session
  that runs in its own git worktree
- When: the user clicks the worktree's branch in the pane's bar
- Then: a Ghostty shell opens in the folder the agent works in — the picked
  folder's place inside the worktree — so the user can look at, run and
  commit the agent's work by hand
- and on a Mac the app hands the folder to Ghostty.app (`open -a`), which
  opens it in the instance already running, as a window or a tab as
  Ghostty's own settings say; elsewhere it runs `ghostty
  --working-directory=<folder>`; Ghostty has no Windows build
- and the server takes the folder from the session's own record, never from
  the request (POST /api/agent/chat/:id/ghostty), and hands it to Ghostty as
  one argument, never through a shell
- and the setting is off by default and kept in .specdriven/settings.yaml
  (`ghostty`); off, the branch stays a plain label and the route refuses
  with a 409
- and without Ghostty the setting's hint says where to get it and a click
  toasts the same (502); a worktree removed since says its folder is gone
  (404), and a launcher that fails says why
- and the demo and the hosted app run on a server, not the user's machine:
  they hide the setting, and refuse it and the route with a 403

[test: Ghostty is the app bundle on a Mac, the binary on PATH elsewhere, and nothing on Windows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L107 ]
[test: the folder is handed over as one argument, never through a shell : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L127 ]
[test: the Ghostty setting defaults to OFF and only an explicit true turns it on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L138 ]
[test: the state reports the Ghostty setting and whether Ghostty is installed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L145 ]
[test: the Ghostty setting round-trips through the settings file, OFF stored as an absent key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L154 ]
[test: the demo and the hosted app cannot turn Ghostty on, nor open it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L167 ]
[test: the open-in-Ghostty route is a POST on a session : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L184 ]
[test: a worktree session opens Ghostty in the folder its agent works in, inside the worktree : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L189 ]
[test: with the setting off, Ghostty missing or the folder gone, nothing opens and the reason is said : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L198 ]
[test: a launcher that fails is reported, not swallowed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/ghostty.test.ts#L223 ]
[test: with Ghostty on, a click on the worktree's branch asks the server to open a shell there, and a refusal is toasted : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktreePane.test.tsx#L229 ]

## S11: The session popover shows the folder, the branch and the context window @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a session in the coding agent pane
- When: the user clicks the ring beside the session's name in the pane's
  header, as in Claude Desktop
- Then: a popover opens on the folder the session works in (its name, then
  the folder it sits in, the home folder written as ~), the branch — for a
  worktree session the session's own branch with a Worktree tag, the branch
  it was made from and where the worktree is; otherwise the branch the folder
  has checked out, or "Not in a git repository" — and how full the agent's
  context window is
- and the window reads "15% used · 151.5k / 1M" over a thin bar split into
  what fills it (MCP tools, system tools, messages, system prompt, memory
  files, skills), the reserve the agent keeps for compacting and the free
  space, each named in a legend with its tokens and share; the parts keep
  their colours as they grow, and tool schemas the agent has not loaded are
  listed but not counted
- and under the legend each part made of things — MCP tools, memory files,
  skills, system tools — opens on a list of them, biggest first, with the
  count beside its name ("MCP tools 132")
- and the ring fills with the share in use and says it ("15%"), amber from
  70% and red from 90%; it stays empty until the agent has counted
- and the agent counts its window once the session is ready, after every
  turn once the message box is free again, and after compacting; Refresh
  asks it to count every category with the API ("Measured"), and waits
  while a turn runs; the count comes down the session's stream, and the log
  keeps only the newest
- and Claude reports what fills the window and offers Refresh; Codex reports
  the count and its window's size alone; an agent that reports nothing (Pi)
  says so; POST /api/agent/chat/:id/context refuses with a 409 an agent that
  cannot count on request, or a session still starting
- and the session list leaves the count out and the session's record keeps
  its totals only; the demo's simulated session counts too; the home folder
  is never sent from the demo or a shared server

[test: a worktree session shows its folder, branch, base and the window by category : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L232 ]
[test: Refresh is there only for an agent that counts on request, and waits for the turn : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L255 ]
[test: an agent that counts nothing says so, and one that counts says when : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L271 ]
[test: a measured count says so, and a count with no window shows no bar : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L279 ]
[test: the header button shows how full the window is, and nothing while unknown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L287 ]
[test: write counts the way Claude Desktop does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L99 ]
[test: give a share of the window to one decimal : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L113 ]
[test: the home folder is ~, and a long path loses its middle, whole folders first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L124 ]
[test: a folder's parent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L137 ]
[test: the percentage needs a window : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L147 ]
[test: the bar draws used parts in their colour order, then the reserve and free space : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L159 ]
[test: an agent with totals only gets one used part, a derived reserve and what is left : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L179 ]
[test: a context event leaves the transcript as it was : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L191 ]
[test: the header ring opens the session popover on the folder, its branch and the window : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentRail.test.tsx#L156 ]
[test: Refresh asks the agent to count every category, and a count on the stream moves the ring : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentRail.test.tsx#L249 ]
[test: a provider's context count reaches the pane, the log keeps the newest, and the record its totals : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L539 ]
[test: the pane's Refresh asks the provider to count again, and is refused where it cannot : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L587 ]
[test: a demo session counts its context window, and counts it again on request : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demoAgent.test.ts#L303 ]
[test: Codex's token usage is the context count, the last request's tokens of the model's window : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/codexChat.test.ts#L1002 ]
[test: a Codex session shows its context count as Codex reports it, once per change : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-codex/test/codexChat.test.ts#L1019 ]

## S12: Each session has its own tab, at most five @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the coding agent pane with sessions open, as in Claude Code
- Then: the pane's header line holds one tab per open session, on the one
  line with the pane's chips and buttons rather than on a row of its own,
  in the order they started, each with its agent's mark (the one the model
  picker shows for that agent, else a robot), a dot on the mark's corner for
  how it is doing (working, waiting for an answer, ready, ended, failed),
  and its name; the full name, the agent, its state and its folder show on
  hover
- When: the user clicks a tab, or moves to it with the arrow keys, Home or
  End
- Then: the pane shows that session's transcript and composer, its tab in
  front; the other sessions run on behind it, each followed live,
  so their dots keep up and a question one of them asks still raises a toast
- and on reload every open session comes back as a tab, the one last shown
  in front
- When: the user clicks the + after the tabs
- Then: the new-session screen opens on a "New session" tab of its own,
  which has nothing to close and goes when another tab is picked
- and at most five sessions are open at once, ended ones included, since an
  ended session keeps its tab until it is closed: with five open the + is
  greyed out and says "At most 5 sessions — close one to start another",
  the new-session screen says why it cannot send, and POST /api/agent/chat
  (as every other way a session starts — a spec's Start session, a
  self-fix) answers 409 "At most 5 coding agent sessions can be open at once
  — close one first"
- When: the user closes a tab with its ×, a middle-click or Delete
- Then: the session ends and its tab goes, and the tab to its right is
  shown, else the one to its left, else the new-session screen
- and a session whose agent is still working, or waiting for an answer,
  asks "End this session?" first, and No keeps it; one that is ready, ended
  or failed closes at once

[test: each open session has a tab in start order, every one followed, and a click shows its transcript : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L201 ]
[test: each tab leads with its agent's mark, as in the model picker, with the session's dot on it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L225 ]
[test: the arrow keys, Home and End move between tabs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L248 ]
[test: + opens the new-session screen on a tab of its own, until five tabs are open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L267 ]
[test: with five tabs open, ended ones among them, + and the message box wait for one to close : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L281 ]
[test: × closes an idle tab at once and shows the tab to its right : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L296 ]
[test: × on a tab whose agent is at work asks first, and a no keeps the session : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L312 ]
[test: closing the last tab leaves the new-session screen : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L335 ]
[test: tabs run in the order their sessions started, and a closed tab hands over to its right, else its left : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L175 ]
[test: five open tabs, ended ones included, leave no room for another : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L183 ]
[test: a session asks before closing only while its agent is at work : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L190 ]
[test: a tab's tooltip names the session, its agent, its state and its folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentTabs.test.tsx#L196 ]
[test: at most five sessions are open at once, an ended one holding its tab until it is closed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L133 ]

## S13: The pane header says whether the agent spends an account or the API @v1 [proposed]

- Given: an agent that reports its sign-in, such as Claude
- When: the coding agent pane is open — with a session in it, or with none
  yet, on the new-session screen
- Then: the right of the pane's header always shows one of two icons: a
  plug while the agent's calls go through the API — an API key, a bearer
  token, an API proxy or a cloud provider such as Bedrock — or a person
  while it spends a Claude account's plan
- and with no session open the chip speaks for the agent a new session
  would start on, from the server Settings → AI picks for Claude Code or
  Claude Code's own sign-in; once a
  session reports its own sign-in, the chip shows that
- and an account that is not signed in yet still shows the person, in red
- and a sign-in changed in Settings shows in the chip without a reload
- and the chip's tooltip says which of the two it is, API or Account, then
  keeps the agent's own words for the sign-in — the plan's name, the
  proxy's address, who is signed in and where the credential came from
- and a screen reader hears the same word, API or Account, with the
  sign-in's name, the icon itself being silent

[test: the account chip shows the plug for a key, a token, a proxy or a provider, the person for an account : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentAccount.test.ts#L9 ]
[test: the account chip's tooltip says API or Account, then the sign-in, who and where from, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentAccount.test.ts#L20 ]
[test: with no session open, the header shows the plug or the person for the agent a new session starts on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentAccount.test.ts#L57 ]
[test: the header's agent with no session is the one picked, while usable, else the first usable : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentAccount.test.ts#L83 ]
[test: a sign-in change asks again for every list already loaded, so the chip follows it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentAccount.test.ts#L91 ]
[test: describeSignIn says API through the server Settings → AI picked or Claude Code's settings name, or the Claude account and whether it is signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1829 ]
[test: the pane's choices carry the sign-in a new session would start under, when the host says : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1852 ]
[test: the app's choices route carries the sign-in, Not logged in with no one signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/pane.test.ts#L1861 ]

## S14: Switching folders tries the agent's API again @v1 [proposed]

- Given: an agent whose API goes through an endpoint of its own, such as
  Claude signed in with API through a proxy
- When: the user switches folders — opens a code repository, or picks
  another specifications folder
- Then: the app tries the agent's API again from the folder now open, so a
  proxy that went quiet while the user was elsewhere is woken before the
  first turn waits on it; the switch itself does not wait
- and Claude checks the proxy a session in that folder would use — the one
  Settings → AI picks for Claude Code, else the folder's own Claude Code
  settings — up
  to three times, a second apart, and a proxy that refuses the token is an
  answer, not tried again
- and when the API does not answer, the pane says so under its header, with
  the API's address, with or without a session open, and a Retry button
  that tries again from the open folder; once it answers the line goes
- and an agent signed in to an account has nothing to try and shows nothing

[test: a proxy that refuses the token is an answer: not tried again, and reported as not ready : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L87 ]

[test: opening a code repository tries the agent's API from it, and the choices carry the answer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L118 ]
[test: picking another specifications folder tries the API again from that folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L128 ]
[test: a settings change that switches no folder tries nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L136 ]
[test: Retry tries again from the open folder and the answer replaces the last one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L144 ]
[test: an agent with nothing to try has no answer, and a try that throws is a failed one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L155 ]
[test: tries that overlap share one call to the agent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L169 ]
[test: the pane warns of an API that did not answer, with Retry, and says nothing once it does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentReconnect.test.ts#L180 ]
[test: a proxy that answers is reported as answering, after one check with the server's key : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L62 ]
[test: an unreachable proxy is tried again a moment later, and answers the second time : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L70 ]
[test: a proxy that never answers is reported down after every try, naming its address : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L77 ]
[test: a proxy that answers something other than the model list still answers : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L95 ]
[test: an account sign-in has nothing to try, and a pick Settings → AI cannot use is said : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L99 ]
[test: the proxy is the one the folder's own Claude Code settings name, when Settings → AI picks none : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L107 ]
[test: withReconnect gives the provider the app's reconnect hook : https://github.com/SpecDriven/plugins/blob/main/plugins/agent-claude/test/reconnect.test.ts#L118 ]

## S15: Up and Down recall sent messages @v1 [proposed]

- Given: the coding agent pane's message box, with a session or on the
  new-session screen, and messages sent from this device before
- When: the user presses Up with the caret on the box's first line
- Then: the box shows the message sent last; each further Up shows the one
  before it, and at the oldest it stays
- and Down shows the one after, and past the newest the box gets back the
  draft that was being typed when Up was first pressed
- and Down recalls nothing until Up has, and inside a message of several
  lines the arrows move the caret as they always did
- and the history is one list for every session, kept on the device: the
  last 100 messages, a message sent twice in a row kept once
- and while the "/" popup is open the arrows move through its commands
  instead

[test: a sent message joins the history, once in a row, the oldest falling off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L70 ]
[test: Up walks back through sent messages and Down returns to the draft : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L82 ]
[test: Up and Down recall sent messages, from the box's first and last line only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L179 ]

## S16: /help lists the commands @v1 [proposed]

- Given: the coding agent pane's message box
- When: the user sends `/help`
- Then: a panel over the box lists every "/" command — the pane's own and
  the ones the session's agent reported — each with its arguments and what
  it does, and the box's keys
- and nothing is sent to the agent, so it answers while the agent is
  mid-turn and on the new-session screen, where it says the agent's own
  commands are listed once a session has started
- and `/help` is in the "/" popup with the agent's commands; an agent with
  a `/help` of its own has one row there, and the pane still answers it
- and Escape, the panel's close button or the next message closes it

[test: /help is the pane's own command, listed beside the agent's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L99 ]
[test: /help lists the commands in the pane and sends nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L211 ]

## S17: The open feature or file goes with a message @v1 [proposed]

- Given: the coding agent pane beside a feature, or — with a code
  repository open — beside a file in the Files tab
- When: the user sends a message
- Then: the agent is told the open file in a line after the user's words,
  by its path — relative to the folder the agent works in, in full when it
  is elsewhere (a specification while the session runs in the code
  repository), and in the worktree for a worktree session — and reads it
  itself
- and the message box shows the file as a chip above the text, dashed
  because it changes as the main pane does
- and the chip's pin keeps the file in the context when something else is
  opened; a kept file's chip is solid, and the newly opened one joins it
- and every chip has a remove button: removing a kept file drops it, and
  removing the open file stops the open file going with messages — on this
  device, until the chip the row then offers adds it back
- and the message's bubble in the transcript names the files it went with
- and a "/" command goes to the agent as it is, with no files
- and the server takes only paths inside the open folder, or files picked
  with "@" in the folder the session works in (S33), at most 20

[test: the open file goes with a message unless removed; pinned files stay : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L113 ]
[test: the open feature goes with a message; it can be kept, removed and added back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L241 ]
[test: a message to a running session carries the files : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L309 ]
[test: a file is named relative to the agent's folder, or in full outside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L949 ]
[test: the files follow the user's words in one line; a /command goes as it is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L962 ]
[test: only paths inside the open folder are taken : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L970 ]
[test: a message's files are shown under it and told to the agent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L982 ]

## S18: Switching folders closes the other folder's sessions @v1 [proposed]

- Given: the coding agent pane with sessions open in one folder — a
  specifications folder, or a code repository opened in its place
- When: the user switches to another folder
- Then: every session started while the other folder was open ends, as
  its tab's × would end it, before the switch is done: its agent stops, its
  record says it ended, and a worktree of its own goes unless something in
  it is uncommitted
- and its transcript ends with "The folder was switched; this session
  belonged to another folder." where a tab closed with × says "Session
  ended."
- and a session belongs to the folder open when it started, even when the
  pane picked another folder for it to work in
- and the pane is ready for the folder now open: the closed sessions' tabs
  go, the new-session screen shows with the new folder's default, files
  kept from the other folder go, and the agents' models are read again
- and a toast says how many sessions were closed, as "Closed 2 coding agent
  sessions from the other folder"
- and picking the folder that is already open, or a settings change that
  switches no folder, closes nothing

[test: a session belongs to the folder open when it started, not the folder the pane picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L96 ]
[test: picking another specifications folder closes the sessions of the one before, before it answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L103 ]
[test: opening a code repository closes the specifications folder's sessions, and switching back closes its : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L119 ]
[test: the open folder's own sessions stay, and a change that switches no folder closes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L128 ]
[test: the pane drops the closed sessions' tabs after a switch and opens on the new-session screen : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L137 ]
[test: a closed session's transcript says it belonged to another folder; a folder written with a slash is the same folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L154 ]
[test: the toast after a switch says how many sessions went, and nothing when none did : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentFolderSwitch.test.ts#L176 ]

## S19: Footer cmponents @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

Repo name followed by branch name followed by '[] Worktree'
Repo name and branch name need max width set so they don't take up too much space compared to other fields in the footer.

![image](/.images/image-markup-6885989d.png)

Note: When Code agent pane has minimal width, the footer is difficult to use.

![image](/.images/image-0956594e.png)

- Then: the bar under the message box reads, from the left: the folder's
  name, the branch the folder has checked out, and the Worktree box; a
  running session shows the folder and the branch — its own for a worktree
  session — and no box (the agent is picked in the model chip, on the right)
- and the folder's name and the branch the folder has checked out are each
  cut off with an ellipsis at about 18 letters, the whole name in the
  tooltip; a folder in no git repository shows no branch, and a detached
  HEAD reads "detached"
- and a worktree session's own branch has no such cap: it takes the room
  the row has free, and is cut off only once the row runs short
- and the branch is read again when a session's turn starts or ends and when
  the window is looked at again, since it changes outside the bar
- and the bar stays one row down to the pane's narrowest (420px) with no
  chip on top of another: a narrowing pane drops, in this order, the chips'
  chevrons, the word "Worktree" (a branch icon stands in), a new session's
  branch, and the folder's icon; past that the folder's and the branch's
  names shorten, and only once they are down to a few letters the model
  chip's — its effort before the model's name, its agent icon never — and
  then the mode's

[test: a new session's bar shows the folder, then the branch it has checked out, then the Worktree box : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L141 ]
[test: a session in the folder itself shows the branch the folder has checked out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L162 ]
[test: the branch is read again when the stamp changes and when the window is looked at again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L175 ]
[test: two readers asking again in the same moment share one answer : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L218 ]
[test: a folder's answer is kept for a while, asked for again once older than the reader allows, and a failed ask is no repository : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L242 ]
[test: a branch is named as git names it, a detached HEAD as detached, and no repository not at all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L263 ]
[test: the folder's and the branch's names are capped below the width any chip may take : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L317 ]
[test: a worktree session's own branch is not capped, so it takes what room the row has : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L332 ]
[test: the bar is one row laid out chip by chip, so a chip gives way and never sits on its neighbour : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L338 ]
[test: a narrowing bar drops its chevrons, the Worktree word, a new session's branch and the folder's icon, in that order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentBarFooter.test.tsx#L362 ]

## S20: The transcript view shows a session at three levels of detail @v1 [proposed]

- Given: a session in the coding agent pane
- When: the user opens the session popover (the ring in the pane's header)
  and picks Normal, Thinking or Verbose in its Transcript row, as in Claude
  Desktop's Transcript view
- Then: the transcript is redrawn at once in that view, and every session on
  this device opens in it from then on; a device that never picked one shows
  Normal
- and Normal is the conversation: a run of two or more tool calls in a row
  is one line that says what they did ("Read 3 files, edited 2 files") and
  opens on the calls themselves; a call still running, a call that failed
  and a call alone stay their own row; what the agent thought is left out,
  with one "Thinking…" line while it is thinking; the notes an agent starts
  with are left out
- and Thinking shows every tool call on its own closed row, as the pane did
  before the views, and what the agent thought, dimmed, above the words it
  led to and streamed as it comes
- and the shell commands the agent runs (its Bash calls) are left out of
  Normal and Thinking, whether they finished, failed or are still running,
  and a subagent's too; a run's line in Normal does not count them
- and Verbose shows everything: every tool call opened on its input and its
  output (long output scrolls in its own box), the shell commands among them,
  what the agent thought, the notes an agent starts with, and how many turns
  the reply took
- and what a subagent said and called sits inside the row of the call that
  started it, which says how many calls it made; under Verbose it is shown
  inline where it happened, a step in
- and the user's messages, the agent's replies, permission and question
  cards, the line that ends a turn and every error are shown in all three
- and the view changes nothing about the session: the server keeps and
  sends the same events whatever the view, so switching needs no reload
- and an agent that does not report its thinking has nothing more to show
  under Thinking than a row per call; the Thinking choice says so in its
  tooltip
- and the demo's simulated session thinks and makes a run of calls, so all
  three views can be tried there

[test: Normal folds each run of tool calls into one line and leaves thinking and start-up notes out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L283 ]
[test: Thinking shows every call on its own row and what the agent thought : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L296 ]
[test: Verbose shows everything, in the order it happened : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L300 ]
[test: a call still running or one that failed stays out of a run in Normal : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L304 ]
[test: Normal and Thinking leave every shell command out, Verbose shows each one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L324 ]
[test: Normal says a thought is happening only while it streams; an error note shows in every view : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L341 ]
[test: a subagent's traffic sits inside its call's row, and inline a step in under Verbose : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L349 ]
[test: a run's line counts each kind of call, in the order they first appear : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L422 ]
[test: thinking streams into one item, and the settled block replaces the stream : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L176 ]
[test: an empty thinking block adds nothing, and a turn's result ends a thought still streaming : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L196 ]
[test: what a subagent says and calls is marked with the call that started it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L208 ]
[test: each transcript view renders its rows, a folded run, the thinking or every call opened : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L532 ]
[test: Normal shows a thought still streaming as one line, and a subagent call says how many calls it made : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L572 ]
[test: a subagent call counts the calls made under it, folded runs and deeper subagents included : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L369 ]
[test: the view is kept on the device, Normal until one is picked and for a value it does not know : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L387 ]
[test: the popover offers Normal, Thinking and Verbose, with Normal picked on a device that never chose : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L203 ]
[test: the Thinking choice says when the agent does not report its thinking : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L218 ]
[test: the popover's Transcript row switches the view, the transcript follows, and the choice is kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentRail.test.tsx#L193 ]
[test: the script streams its text before settling it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demoAgent.test.ts#L164 ]
[test: a demo session starts and plays a scripted Claude Code turn : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demoAgent.test.ts#L215 ]

## S21: A message sent while the agent works waits for the turn @v1 [proposed]

- Given: a session in the coding agent pane whose agent is at work on a
  turn, or waiting for an answer to a permission card
- When: the user types another message and sends it
- Then: it is not refused: it shows at the foot of the transcript in a
  dashed bubble that says "Queued — sent when this turn ends", with the
  images and files it goes with, and the message box is free for the next
- and when the turn ends by itself the first waiting message is sent as the
  next turn, in the place in the transcript where it went, and the session
  works on without going idle between; the ones behind it follow, one a
  turn, in the order they were sent
- When: the user clicks "Send now" on a waiting message, as in Claude
  Desktop
- Then: the turn under way is stopped — the transcript says "Stopped for
  your message." and an open permission card closes — and that message is
  sent as soon as the agent has stopped, ahead of any that waited before it;
  the agent carries on in the same session, with what the stopped turn did
  still in its context
- and each waiting message has a button that takes it back unsent
- and Stop only stops: the waiting messages stay, now saying "Not sent
  yet", and so they do after a turn that failed or one that could not
  start; there "Send now" sends one at once, a message typed then goes at
  once too, and the rest follow the next turn that ends well
- and an agent that cannot be stopped offers no "Send now": its waiting
  messages go when the turn ends
- and at most 10 messages wait at once; a session that ends never sends
  what waited, and its transcript says "Not sent — the session ended"
- and this is the app's doing, the same for every agent (Claude, Codex, Pi,
  OpenCode, any agent plugin): the agent is handed one message a turn
- and POST /api/agent/chat/:id/message answers a `queued` event for a
  message that waits; POST /api/agent/chat/:id/waiting/:messageId/send is
  "Send now" and DELETE /api/agent/chat/:id/waiting/:messageId takes the
  message back, each a 404 once the message has gone

[test: a message sent while the agent works waits, and is sent when the turn ends : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L123 ]
[test: Send now stops the turn and sends the message as soon as it has stopped : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L156 ]
[test: Stop sends nothing after it, and Send now on a waiting message then sends it at once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L191 ]
[test: a turn that failed leaves the waiting messages waiting until a turn ends well : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L211 ]
[test: a waiting message can be taken back, and one that is gone answers 404 : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L229 ]
[test: an agent that cannot be stopped refuses Send now, and at most ten messages wait : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L249 ]
[test: a waiting message keeps its pasted images and hands them to the agent when it goes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L269 ]
[test: a session that ends never sends what waited, and the log still shows it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L285 ]
[test: a waiting message whose turn cannot start is noted, and the ones behind it keep waiting : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaiting.test.ts#L304 ]
[test: a queued message waits under the transcript, and joins it where it was sent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L76 ]
[test: a message taken back leaves the waiting list, and a transcript with none has an empty one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L96 ]
[test: the message box takes a message while the agent works, not while it starts or after it ended : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L109 ]
[test: a waiting message offers Send now where the agent can be stopped or is ready, and never after the end : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L118 ]
[test: a waiting row shows the message, what it waits for, Send now and a way to take it back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L133 ]
[test: the message box sends a message mid-turn, and Send now and remove on a waiting one call the server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L182 ]

## S22: A message that waited is tried again before its failure shows @v1 [proposed]

- Given: a message that waited for a turn (S21), sent when the turn ended or
  by "Send now"
- When: "Send now" stops the turn under way
- Then: that turn ends with a quiet "Turn stopped" footer, not a red "Turn
  failed (during execution)", and what the agent said about being stopped
  (Claude Code's `[ede_diagnostic] …` line) is not shown
- When: the message's own turn fails before the agent has said anything
- Then: the message is sent again, with no new bubble and no error shown,
  up to 3 more times; only a fourth failure is shown, and the messages that
  wait behind it keep waiting as after any failed turn
- and a try that gets through shows no failure, and the waiting messages
  follow it as usual
- and a failure after the agent began to answer, a turn the user stopped
  with Stop, and a message typed while no turn was under way are not tried
  again: their failure is shown at once
- and this is the app's doing, the same for every agent plugin

## S23: The session popover lists the MCP servers and turns them on, off and signs in @v1 [proposed]

- Given: a running session of an agent that lists its MCP servers (Claude)
- When: the user opens the session popover (S11)
- Then: under the context window a row "MCP servers" says how many servers
  the session has, and opens on one line per server: a dot for how it stands
  (green connected, amber needs sign-in, red failed, grey disabled, pulsing
  while it connects), its name, where it is configured (project, user,
  local, claude.ai, or SpecDriven for a server the app handed the session)
  and its status in words ("Connected · 3 tools", "Needs sign-in", "Failed",
  "Disabled", "Connecting…")
- and the row opens by itself, with a dot beside the count, when a server
  failed or needs a sign-in
- and each server has a switch: off disables the server, on enables it
  again; the row follows the agent's answer, and a refusal is shown with the
  agent's words
- and a server that needs a sign-in has a "Sign in" button: the agent starts
  the sign-in, the app opens its page in the browser and keeps it in the row
  as "Open the sign-in page"; the list then asks again every two seconds,
  for up to five minutes, until the server no longer needs it
- and a failed server has a "Reconnect" button, and its error as a tooltip
- and the list is the agent's answer at that moment: asked when the popover
  opens and after every action (GET /api/agent/chat/:id/mcp, and POST the
  same with the server's name and enable, disable, reconnect or
  authenticate), never kept in the session's log or record
- and the routes answer 409 for an agent that does not list its MCP servers,
  a session still starting or ended, and an action the server does not
  offer, and 404 for a server the session does not have; an agent with no
  list (Codex, OpenCode, Pi) shows no row
- and the demo's simulated session has four servers to try it on: two that
  work, one that wants a sign-in and one that failed

[test: each status has its words, and a failure outranks a sign-in for the row's warning : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L321 ]
[test: the row counts the servers and opens by itself when one wants something : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L331 ]
[test: a server's row says where it comes from and how it stands, with a switch that is on unless disabled : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L341 ]
[test: Sign in is offered where a sign-in can start, Reconnect where a server failed, each with a button class : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L353 ]
[test: a started sign-in leaves its page as a link while the server still needs it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L371 ]
[test: before the agent answered the count waits; no servers and a failed list say so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L380 ]
[test: the popover has the row only for an agent that lists its servers, and only while the session runs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/sessionRail.test.tsx#L391 ]
[test: the popover lists the MCP servers, a switch turns one off, and Sign in opens the page and waits for the server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentRail.test.tsx#L282 ]
[test: the popover's MCP servers are the provider's, and each action is relayed and answered with the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L638 ]
[test: MCP servers are refused for an agent that does not list them, a session still starting, and an ended one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L729 ]
[test: a demo session lists its MCP servers, and turning one off, signing in and reconnecting change the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/demoAgent.test.ts#L338 ]

## S24: A coding session is told the repository's default branch @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a coding agent session about to start in a folder in a git repo,
  whose default branch may not be `main` (`develop`, `trunk`, `master`)
- When: the session's first turn goes to the agent
- Then: a line after the user's words tells the agent the repository's
  default branch and the remote it is on — saying it is not `main` when it
  is not — and to branch from it, compare with it and open pull requests against it —
  and which branch the session is on: the checked-out branch, or for a
  worktree session its own branch and the branch it was made from, or that
  HEAD is detached
- and the transcript shows the user's words alone; a first turn that is a
  `/command` goes as typed, and the line goes with the next turn instead;
  only one turn ever carries it
- and the default branch is the one the remote's HEAD names
  (`refs/remotes/origin/HEAD`, which a clone records); a remote added by
  hand has none, so the app asks the remote (`git ls-remote --symref`, five
  seconds at most) and records the answer as a clone would have, so the
  agent's own git tools find it too
- and with the remote out of reach the remote's `main`, else its `master`,
  stands in, and the remote is not asked again for five minutes; with no
  remote at all it is the local branch `init.defaultBranch` names, else
  `main`, else `master`
- and a repo whose only remote is not called `origin` is read through that
  remote
- and a folder in no git repo, or a repo where nothing names a default
  branch, gives no line; this works for every agent, since the app adds the
  line to the turn it hands the agent
- and worktree sessions start from this same branch (see "A session can run
  in its own git worktree")

[test: a coding session's agent is told the repository's default branch with its first turn : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L545 ]
[test: a worktree session starts from the default branch origin names, and its agent is told the branch it is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L561 ]
[test: a first turn that is a /command leaves the git line for the next turn, which is told it once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L579 ]
[test: a session in a folder that is no git repository is told nothing of git : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L614 ]
[test: a session on a detached HEAD is told so, beside the default branch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L620 ]
[test: a clone knows its remote's default branch by whatever name it has, without asking the remote : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L71 ]
[test: a remote added by hand is asked, and its answer recorded as a clone would have : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L80 ]
[test: with the remote out of reach its main, else its master, stands in — and it is not asked again at once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L93 ]
[test: a repo whose only remote is not called origin is read through that one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L112 ]
[test: a repo with no remote takes the branch init.defaultBranch names, else main, else master : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L119 ]
[test: ls-remote --symref output is read for the branch HEAD points at : https://github.com/SpecDriven/specdriven-app/blob/main/tests/defaultBranch.test.ts#L132 ]

## S25: A permission card asks before the agent uses a tool @v1 [proposed]

- Given: a session in the coding agent pane whose agent has a permission
  gate, in a mode that does not let a tool call through by itself
- When: the agent wants to use the tool
- Then: the turn waits and a card shows in the transcript where the call
  would run: a title — the agent's own, else "Claude wants to use Bash",
  with the agent's and the tool's names — a one-line summary of the call,
  and the call's input behind an "Input" row that opens
- and the session is waiting for an answer: its tab's dot says so, and a
  message sent meanwhile waits for the turn (see "A message sent while the
  agent works waits for the turn")
- and the card offers "Allow once" and "Deny…", and "Allow always" only
  when the agent suggested a rule with the request and can keep one; its
  tooltip says whether the rule holds for the rest of the session or is
  kept
- When: the user clicks "Allow once" or "Allow always"
- Then: the call runs with the input the card showed, the card says
  "Allowed" in place of its buttons, and the turn carries on; "Allow
  always" also applies the suggested rule, so the agent stops asking for
  this, and for a request that came with no rule it is a plain allow
- When: the user clicks "Deny…"
- Then: the card asks "Why not?" in a box whose text the agent reads; Enter
  or Deny sends the denial with that reason, or with "Denied in SpecDriven"
  when the box is empty, Back returns to the buttons, and the card then
  says "Denied"
- and several cards can be open at once; the session works on when the last
  of them has its answer
- and a card nobody answered closes by itself as denied: "Denied (stopped)"
  when the turn is stopped (Stop, or "Send now" on a waiting message), when
  the agent takes its request back or when the turn ends with the card
  still open, and "Denied (session ended)" when the session ends
- and a question the agent asks (Claude's AskUserQuestion) shows as a
  question card instead: each question with its options — one pick, or
  several where the question allows — and an "Other…" box for what the
  options do not cover; "Send answers" is ready once every question has an
  answer, "Skip" dismisses the card unanswered, and the card then says
  "Answered" or "Dismissed"
- and an answer to a card that has already closed is refused with a 404
  "no such permission request — it may have been answered"
- and this is the app's doing, the same for every agent with a permission
  gate; an agent with none shows "No permission gate" in the bar and never
  a card
- and POST /api/agent/chat/:id/permission takes the `requestId` and the
  `behavior` (allow or deny), with a `message` for a denial, `remember` for
  "Allow always" and `updatedInput` for a question's answers

[test: permission requests become cards that resolve in place : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L132 ]
[test: a permission card offers Allow always only with a rule to keep : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L594 ]
[test: a question card lists the options and a way to send answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentPane.test.tsx#L615 ]
[test: the pane's permission card answers the provider, and a withdrawn or ended question is denied : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L157 ]

## S26: MCP servers before a session are listed, turned on and off and signed in to from the header's ⋯ menu @v1 [proposed]

- Given: the new-session screen, with an agent picked that manages its MCP
  servers before a session (Claude)
- When: the user opens the header's ⋯ menu and chooses "MCP servers…"
- Then: a dialog "MCP servers" opens, naming the agent and the folder a
  session would start in — the folder the screen picked, else the default
  one — and lists every MCP server a session started there would get, asked
  of the agent with no session running
- and a line under the title counts the servers and their tools, and says
  what the tools take of a new session's context window, in tokens and as a
  share of the window, and how much more once the tools the agent loads on
  demand are loaded
- and each server's line is the session popover's (S23): its dot, its name,
  where it is configured and how it stands, a switch that turns it off and
  on, "Sign in" for one that needs it — the page opens in the browser, stays
  in the line as a link, and the list asks again every two seconds for up
  to five minutes — and "Reconnect" for one that failed; a refusal is shown
  with the agent's words
- and the ⋯ menu is there only for an agent that manages its MCP servers
  before a session, and stays while a session is open, its turn running or
  not: then it is that session's agent, and the dialog is about the folder
  the session works in — inside its worktree, when it has one
- and the list is the agent's answer at that moment (GET
  /api/agent/agents/:agent/mcp with the picked folder as `cwd`, and POST the
  same with the server's name and enable, disable, reconnect or
  authenticate); closing the dialog tells the agent, which may stop what it
  kept running for it (POST /api/agent/agents/:agent/mcp/release)
- and the routes answer 409 for an agent that does not manage its MCP
  servers and for an action the server does not offer, 404 for a server the
  agent does not list and 403 in a hosted workspace; the read-only site has
  none of them
- and the demo's simulated Claude has four servers to try it on, kept in
  memory folder by folder

[test: the header's ⋯ menu offers MCP servers… before a session, for an agent that manages them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L502 ]
[test: the header's ⋯ menu stays while a session is open, for that session's agent where it works : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L534 ]
[test: an agent that does not manage its MCP servers has no ⋯ menu : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L588 ]
[test: the line under the title counts the servers, their tools and what they take of the window : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L143 ]
[test: the dialog lists the agent's servers, shows the one picked, and turns one off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L320 ]
[test: Sign in opens the agent's page, keeps a link to it, and the list asks again until the server connects : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L371 ]
[test: an agent that cannot be asked says why, and one with no servers says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L468 ]
[test: the dialog's MCP servers are the provider's, asked with no session, for the folder a session would start in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L295 ]
[test: MCP servers before a session are refused for an agent that does not manage them, and never offered read-only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L397 ]
[test: the demo's MCP servers are listed, changed, added and deleted in memory, folder by folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L484 ]

## S27: MCP servers before a session can be added and deleted @v1 [proposed]

- Given: the "MCP servers…" dialog of an agent that manages its MCP servers
  before a session
- When: the user clicks "Add server"
- Then: a form stands where the server's details stood and takes the
  server's name (letters, numbers, hyphens and underscores), where it is
  kept — "This folder only", "All my folders" or "Shared with the repo", of
  those the agent takes, the first picked — and its kind: "Command" with
  the command, its arguments one per line and its environment as NAME=value
  lines, or "HTTP" or "SSE" with the url and its headers as Name: value
  lines
- and "Shared with the repo" says that the server is kept in a file the
  repo commits, and that anything typed, secrets included, goes into it
- and what is missing or wrong is said in the form and nothing is sent: no
  name, a name already listed, no command, a url that is not http or https,
  a line that is no pair
- and "Add server" hands the draft to the agent: the new server is listed
  and shown, and a refusal stays in the form in the agent's own words
- When: the user picks a server the agent can delete and clicks "Delete
  server…"
- Then: the dialog asks once more in place, saying where the server is
  taken from, and "Delete" removes it from there — the place the list says
  it is kept, never one the request names
- and a server the agent cannot delete — one the app handed over, one of a
  claude.ai account or of a plugin — has no Delete
- and POST /api/agent/agents/:agent/mcp/servers takes the draft with the
  picked folder as `cwd`, answering 400 for a draft that does not hold;
  DELETE the same takes the server's name and the folder in the query,
  answering 409 for a server that cannot be deleted

[test: Add server takes the form's draft to the agent, and Delete asks once more before it deletes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L400 ]
[test: the form's lines become arguments and name–value pairs, and a draft the server would take : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L167 ]
[test: the dialog's row picks its server, and the form offers what the agent takes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L231 ]
[test: a server's draft is checked for its name, where it is kept, its kind and what that kind needs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L258 ]
[test: a server is added from a checked draft and deleted from where the list says it is kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L353 ]

## S28: MCP servers before a session show their details, their context cost and their usage @v1 [proposed]

- Given: the "MCP servers…" dialog
- When: the user picks a server in the list; the first is picked until then
- Then: the right side says how the server stands, and why when it failed;
  where it is kept, or where it comes from when that is no place the agent
  can delete it from; its kind; its command and arguments or its url; the
  names of the environment variables and headers it is given — never their
  values; and what the server calls itself, with its version
- and "Context" says what the server's tools take of a new session's
  context window, in tokens and as a share of the window with a bar, and
  how much more once the tools the agent loads on demand are loaded; a
  server that is not connected says it is counted once it is
- and "Usage" says how often the server was called, in how many sessions,
  how many calls failed and when it was last used: the app counts the MCP
  tool calls of the sessions it runs, keeps each session's count in its
  record, and sums the sessions of that agent that worked in the folder — a
  session in a worktree counts for the folder it was made from
- and the count covers only sessions the app ran, from the first one it
  counted, which the dialog names; a server never called says "No calls
  counted yet"
- and "Tools" lists the server's tools, the costliest first, each with its
  tokens — "on demand" for one the agent loads only when it looks for it —
  its calls and its errors, then the tools only the count knows: a server
  that is off lists none, yet its calls were counted

[test: a server's details say where it is kept, how it is reached, what it costs and how it was used : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L190 ]
[test: a server's tools stand with their use, the costliest first, then the ones only the count knows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpServersDialog.test.tsx#L155 ]
[test: a session's MCP calls are counted into its record and shown in the dialog's usage : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L434 ]
[test: an MCP tool the agent calls is counted, and a result that comes back an error is its error : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L168 ]
[test: the sessions' counts are summed by server, the longest name that fits a tool taking it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L192 ]
[test: a record's count is read back only where it has the shape, and a record without one says nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcpCatalog.test.ts#L218 ]

## S29: Earlier sessions are listed and open in a tab @v1 [proposed]

- Given: coding agent sessions the user started with a folder open in the
  app, and has since closed
- Then: the app has kept each session's conversation as it went, beside its
  record in the settings folder and never in the data repo: every event of
  its log on a line of its own, without the streamed pieces of a message,
  which the whole message carries, and without the context counts, whose
  totals the record has
- and the record says which folder was open, the first message that is no
  /command cut to one short line, how many messages the user sent and when
  the session was last active
- and a session whose agent never started keeps no conversation, and neither
  does a session of the demo
- When: the user clicks "Earlier sessions", the clock in the pane's header
  line, which is there with or without a tab open
- Then: a dialog lists the open folder's sessions that are closed and whose
  conversation was kept, the last active first, each with its agent's mark,
  its name, its first message where that is not its name, when it was last
  active — how long ago within the day, the date and time before that — its
  folder, its worktree's branch, how many messages it has, and "read-only"
  where a message would not carry it on
- and a session open as a tab, a session of another folder and a session
  from before the app kept conversations are not listed; with none to list
  the dialog says so
- and a filter narrows the list to the sessions that have every word of it
  in their name, first message, folder or branch
- When: the user picks a session
- Then: it opens as a tab and is shown, with its conversation as it was and
  its status ended; no agent is started; the images pasted into it show
  again; and once its tab is closed it is listed again
- and a session the app was closed under opens ended as well: a permission
  card nobody answered is answered as denied, a note says SpecDriven was
  closed while the session was open, and a last line the app was still
  writing is dropped
- and with five tabs open the clock is greyed out and says "At most 5
  sessions — close one to open an earlier one"
- and GET /api/agent/history answers the list; POST
  /api/agent/history/:id/open opens one, answering the session as it is when
  it is open already, 409 when five tabs are open, and 404 for what is no
  earlier session of the open folder or for one whose agent plugin is not
  installed

[test: a session's conversation is kept as it goes, without the streamed pieces, and its record says what the list shows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L148 ]
[test: a session whose agent never started keeps no conversation : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L171 ]
[test: a session started to keep no conversation is not listed once it is closed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L524 ]
[test: the open folder's earlier sessions are listed, last active first, without the open ones, another folder's, or one with no conversation : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L181 ]
[test: an earlier session opens as a tab, ended, with its conversation, and no agent started : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L218 ]
[test: what is no earlier session of this folder does not open, and a sixth tab is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L247 ]
[test: a session whose agent plugin is gone does not open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L265 ]
[test: a session the app went down under opens ended, its open card answered and its torn last line dropped : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L415 ]
[test: pasted images of an earlier session are served again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L463 ]
[test: the kept lines read back as the log, in order, only what parses, a waiting message once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L480 ]
[test: a first message is cut to one short line, and a session id is nothing that steps out of the folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L513 ]
[test: a record reads back as a session only when it says enough to list it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L546 ]
[test: the sessions folder is read as it stands, a missing one as no sessions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L605 ]
[test: an earlier session opened twice at once is one tab : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L629 ]
[test: the header's Earlier sessions button lists the folder's closed sessions, with or without a tab open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L244 ]
[test: a session named after its first message says it once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L279 ]
[test: with no earlier session the dialog says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L288 ]
[test: picking an earlier session opens it as a tab with its conversation, and closes the dialog : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L296 ]
[test: five open tabs leave no room for an earlier session, and the button says so and opens nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L316 ]
[test: the demo offers no earlier sessions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L325 ]
[test: the filter takes every word, in the name, the first message, the folder or the branch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L387 ]
[test: a row says when the session was last active, how long ago within the day and the date before : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L403 ]
[test: a row's facts name the folder, the worktree's branch, the messages and what cannot be carried on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L414 ]

## S30: An ended session continues with the next message @v1 [proposed]

- Given: an ended session in a tab — an earlier one opened from the list, or
  one that ended while its tab was open — whose agent carries a conversation
  on in a new run, as Claude does, and said which conversation the session
  had
- Then: the message box is open and reads "Message Claude to continue this
  session", and the line under it says "This session has ended — your next
  message continues it with Claude"
- When: the user sends a message
- Then: the agent starts again in the folder the session ran in, on the
  conversation it had and with the model, effort and mode it ran on, and the
  message is that conversation's next turn
- and the session is the same one: its tab, its name and its conversation,
  which goes on where it stopped and is kept in the same file; whatever the
  run before still says reaches nobody
- and a worktree session whose worktree was removed when it closed gets it
  back at the same path, on its branch, before the agent starts; closing the
  session then tidies the worktree up as before, and an earlier session that
  was only read leaves its worktree as it was
- and when the agent cannot start — the conversation is gone, the sign-in
  fails — the session ends again and says why, the message stays in the
  transcript, and the next message tries again
- and when the folder the session ran in is gone, or its worktree's branch
  is, the message is refused and says so, and the session stays as it was
- and a session of an agent that cannot carry a conversation on, or one that
  ended before its agent said which conversation it had, stays read-only:
  the message box reads "Session ended", the line under it says "This
  session has ended — start a new one with +", and POST
  /api/agent/chat/:id/message answers 409 "The session has ended"

[test: a message carries an ended session on where its agent resumes, as a new run on the same conversation, in the same tab : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L275 ]
[test: a session that ended in its tab is carried on the same way : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L329 ]
[test: an agent that cannot resume, or never said which conversation it had, leaves the ended session read-only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L356 ]
[test: a start that fails ends the session again and says why; the message stays, and the next one tries again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L379 ]
[test: a carried-on run that fails before its start() returns is closed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L342 ]
[test: a session whose folder is gone is not carried on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistory.test.ts#L397 ]
[test: a message to an ended worktree session brings its worktree back on its branch, and the agent runs there again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L650 ]
[test: an ended worktree session whose branch is gone is not carried on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L676 ]
[test: a removed worktree is checked out again at its path, and one that still stands is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWorktree.test.ts#L689 ]
[test: an ended session whose agent resumes takes a message that carries it on, and is followed again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L331 ]
[test: an ended session whose agent cannot resume, or never named its conversation, stays read-only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentHistoryPane.test.tsx#L360 ]

## S31: Approving a plan picks the mode it is carried out in @v1 [proposed]

- Given: a Claude session in plan mode in the coding agent pane
- When: Claude has finished planning and asks to leave plan mode (its
  ExitPlanMode tool, which Claude Code shows as "Claude wants to use
  ExitPlanMode")
- Then: in place of a permission card the transcript shows a plan card,
  "Claude has a plan", with the plan behind a "Plan" row that opens, and a
  dialog "Implement this plan?" opens by itself over the pane with the plan
  in it, rendered as markdown
- and the dialog offers "Permissions for the rest of this session": every
  mode the agent offers but Plan, each with its one-line description,
  starting on the mode new sessions start in (else Accept edits, else the
  first); an agent with no permission modes is asked only whether to go
  ahead
- When: the user clicks "Implement plan"
- Then: the session switches to the mode picked first — the mode chip shows
  it — and the request is then allowed, so Claude carries the plan out in
  that mode rather than the one it had before planning; the card says
  "Approved"
- When: the user clicks "Keep planning…"
- Then: the dialog asks "What should change?" in a box Claude reads; "Keep
  planning" denies the request with those words (or a plain "keep
  planning"), the mode stays Plan, and the card says "Kept planning"; Back
  returns to the modes
- and closing the dialog (×, Escape, a click outside) answers nothing: the
  request stays open on its card, "Review plan…" opens the dialog again,
  and it does not open again by itself when the transcript is shown again
- and a plan nobody answered closes like any card: "Not approved (stopped)"
  or "(session ended)"
- and POST /api/agent/chat/:id/permission takes a `permissionMode` with an
  allow: the session switches to it before the request is answered, a value
  that is not a mode is refused with a 400, and a switch the agent refuses
  leaves the request unanswered

[test: an approved plan switches the session to the mode picked before the call runs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L202 ]
[test: only ExitPlanMode with a plan is a plan : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L114 ]
[test: every mode but plan is offered, starting on the default, else Accept edits, else the first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L120 ]
[test: keeping Claude planning tells it what the user said, or just to keep planning : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L130 ]
[test: a plan card shows the plan and says how it was answered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L137 ]
[test: the dialog opens by itself and Implement plan answers with the mode picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L156 ]
[test: Keep planning sends what should change as a denial : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L172 ]
[test: closing the dialog answers nothing, and Review plan brings it back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L188 ]
[test: an agent with no permission modes is asked only whether to go ahead : https://github.com/SpecDriven/specdriven-app/blob/main/tests/planApproval.test.tsx#L202 ]

## S32: The pane says the agent is working whenever it works @v1 [proposed]

- Given: a session in the coding agent pane whose turn has ended, so the
  line under the message box shows the keys again
- When: the agent takes up work by itself — a background task of its own
  has finished, a wake-up it scheduled has come due, it carries on after a
  Stop — and its words, its thinking or a tool call arrive with no message
  sent from the pane
- Then: the session is at work again: the line under the message box says
  "Claude is working — Enter queues a message for when this turn ends", the
  tab's dot lights up and Stop is offered, until that turn's result
- and a message sent meanwhile waits for that turn as it would for one the
  pane sent (S21), and goes when it ends
- and this is the app's doing, the same for every agent: an agent plugin
  need not say that a turn began
- and what a subagent says does not start a turn: it may trail the turn
  that started it, and nothing of its own would end one
- and the line that says the agent is starting or working is shown in the
  accent colour, apart from the grey hints around it

[test: an agent that speaks outside a turn is working until that turn's result : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L476 ]
[test: the message box sends a message mid-turn, and Send now and remove on a waiting one call the server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentWaitingPane.test.tsx#L182 ]

## S33: @ picks a file for the context @v1 [proposed]

- Given: the coding agent pane's message box, with a session or on the
  new-session screen
- When: the user types "@" at the start of the message or after a space
- Then: a list over the box offers files from the folder the session
  works in, then — when that is another folder — from the open folder,
  marked with its name; with nothing typed after the "@" it lists the files
  nearest the top of the folder
- and what is typed after the "@" narrows the list as the Files tab's
  name search does: the matched letters stand out, and the files the
  repository ignores are never listed, nor the app's own store under
  `.specdriven/`
- and the list holds at most 20 files from the session's folder and 10
  from the open folder, best matches first
- and Up and Down move through the list, Enter or Tab or a click picks a
  file, and Escape closes the list; with no file matching, the list says so
  and Enter sends the message
- and a picked file takes the place of the "@" and what was typed after it
  as `@<path>`, its path in the folder it was listed from, and joins the
  files that go with the message as a kept chip, so it goes with every
  message until removed — the line naming those files tells the agent
  where each one is (S17)
- and an "@" inside a word, as in an e-mail address, opens nothing

[test: an @ at the caret opens the list, an e-mail address does not : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L331 ]
[test: a file picked from the list is named in the message and goes with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentComposer.test.tsx#L347 ]
[test: the session folder's files come first, then the open folder's, each named for where it goes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1037 ]
[test: an absolute path is taken only inside the session's folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1024 ]
[test: a file picked in the session's folder goes with a message, told relative to it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1080 ]
