# Tasks

**Created by:** vydra

**Updated by:** vydra

Simple task manager suitable for a small team.

Support deep link just like Features.

Integrate with Google Calendar

## S1: A bare folder url opens that tab @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Tasks setting is on and the folder holds at least one task
- When: the user opens `/tasks` — no task after the folder — from the address
  bar, a shared link or a reload
- Then: the Tasks tab opens on the first task it lists, the same one `g t` and
  the collapsed rail's Tasks icon go to, and the address bar canonicalises to
  that task's own url, so a reload reopens it
- and `/roadmap`, `/notebook` and `/models` behave the same way for their own
  tabs, the notebook opening on its newest entry
- and a folder that holds nothing, or whose tab is switched off, goes home
  rather than opening an empty pane

## S2: Add task to Google Calendar @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: a task is open, and "Google Calendar" is switched on in Settings →
  Tasks — off by default, kept with the Tasks plugin's own settings, and off
  there is no calendar button on any task
- When: the user presses "Add to calendar" in the task's header
- Then: a small dialog proposes how long the task will take — asked of the
  local `claude` CLI in one short turn, with no tools and no session record,
  when the CLI is on PATH; otherwise a picker of 15m, 30m, 1h, 2h, 4h and 8h
  — and a start time, the next quarter hour
- When: the user adjusts either and presses "Add to Google Calendar"
- Then: the estimate is written on the task as one metadata line under its
  heading, `**Estimate:** 1h 30m`, beside the assignment and the status, and
  Google Calendar opens in the browser on a prefilled event: the task's name,
  the start and the end the estimate gives, and the task's text with a link
  back to it — nothing is written to Google without the person's say-so
- Otherwise: the estimate reads `30m`, `2h` or `1h 30m`; a line the app
  cannot read as one, `**Estimate:** two days`, stays in the body as ordinary
  text rather than being lost, and a task that already carries an estimate
  proposes that one instead of asking again

[test: the Google Calendar setting is off unless explicitly turned on : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L242 ]
[test: the Google Calendar switch the app kept is taken over once, and stays off when switched off : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L227 ]
[test: the calendar chip shows only while Google Calendar is switched on : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendarChip.test.tsx#L98 ]
[test: Settings → Tasks flips the Google Calendar switch : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendarChip.test.tsx#L110 ]
[test: a task's calendar form opens on a model's estimate, and keeps the one it was made with : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendarChip.test.tsx#L120 ]
[test: a task's calendar form opens empty when no model proposes, and on the task's own estimate without asking : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendarChip.test.tsx#L137 ]
[test: the estimate route is 404 while Google Calendar is switched off : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L115 ]
[test: the estimate route asks the agent once, with no tools, and answers in minutes : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L96 ]
[test: the estimate route is 503 without an agent's CLI, 404 for a task that is not there, and 502 when the agent fails : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L123 ]
[test: a turn the API refused carries its own words : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L143 ]
[test: a proposal that is not a number is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L150 ]
[test: an agent exiting without an answer is 502, and the prompt asks for minutes only : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L208 ]
[test: falls back to the presets when no proposal comes : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/addToCalendarForm.test.tsx#L47 ]
[test: says when Claude proposed the estimate, and asks while it thinks : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/addToCalendarForm.test.tsx#L39 ]
[test: offers the stored estimate, a start time, and the Google Calendar link : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/addToCalendarForm.test.tsx#L27 ]
[test: an estimate that does not parse disables the link : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/addToCalendarForm.test.tsx#L59 ]
[test: the default start is the next quarter hour : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendar.test.ts#L75 ]
[test: the Google Calendar link carries the title, UTC start and end, and the details : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/calendar.test.ts#L57 ]
[test: an estimate parses minutes, hours and both, and formats back canonically : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskEstimate.test.ts#L10 ]
[test: an estimate outside one minute to a week, or in words, is not one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskEstimate.test.ts#L27 ]
[test: the Estimate line is read and written like the assignment's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskEstimate.test.ts#L38 ]
[test: a page parses its Estimate line in any order, and writes it before the status : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L154 ]
[test: a page with an estimate it cannot read keeps the line as body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L165 ]
[test: a task's estimate is saved and cleared through its document : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L219 ]

## S3: Reorder tasks by dragging @v1 [proposed]

- Given: the Tasks tab lists its tasks, top level first, then each subfolder
- When: the user drags a task and drops it on another task's row
- Then: a line on the row's upper or lower edge shows where it will land, and
  the task goes there — before or after that task, in its folder
- and dropping it on a subfolder's header puts it at the top of that folder,
  a `git mv` of the task and its document, committed and pushed like a rename
- and each task's ⋯ menu offers Move up, Move down and Move to folder… —
  Move up greyed out on the first task, Move down on the last
- and the order is kept in an `order.txt` beside the tasks, one file name per
  line, top to bottom, which the sync tick commits; the task files are left
  as they are
- Otherwise: a task the order does not name — a teammate's new task, a file
  dropped in by hand — is listed after the named ones, in name order; a
  renamed task keeps its place and a deleted one leaves the order
- and when two teammates reorder at once git merges the two orders where it
  can; where it cannot, ours stands with every task only theirs names added
  at the end, so the sync never stalls on it

[test: an order file lists names once, in order, and merges without losing a task : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L65 ]
[test: tasks list in name order until moved, and a move keeps its place : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L86 ]
[test: a renamed task keeps its place, and a deleted one leaves the order : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L122 ]
[test: a task moved to another folder takes its document, and both orders follow : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L135 ]
[test: two teammates reordering apart are both kept by git's own merge : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L204 ]
[test: two teammates reordering the same spot merge on the next sync : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L217 ]
[test: a drop lands before the row's page or after it, and a drop in place moves nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L237 ]
[test: Move up and Move down step one place, and stop at either end : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L251 ]
[test: the sidebar groups keep the listing's order and show empty folders : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L260 ]
[test: the tasks routes list folders, move a task and manage a folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L272 ]

## S4: Task folder menu @v1 [proposed]

- Given: the Tasks tab, with a "+ New folder" button beside "+ New task"
- When: the user opens a subfolder's ⋯ menu, as on a folder in the Specs tree
- Then: it offers New task here, New folder here, Rename and Delete
- and a new folder shows at once, empty, and starts with an empty
  `order.txt` so git keeps it
- and Rename keeps the folder's place and slugifies the name; with tasks in
  it, a `git mv` of the folder and of their documents, committed and pushed,
  and a task open in the pane follows to its new url
- and Delete names how many tasks go with the folder before it removes them,
  committed and pushed

[test: a task folder is created empty, renamed with its tasks, and deleted with them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L161 ]
[test: the tasks routes list folders, move a task and manage a folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskOrder.test.ts#L272 ]

## S5: The tasks folder is created and synced @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- Given: the Tasks setting is on — it is off unless explicitly turned on
- When: a sync tick runs and the data folder has no 'tasks' folder
- Then: the 'tasks' folder is created, once; a folder that already exists is
  left as it is, its pages untouched
- and while the setting is off, a sync tick never creates it
- and every sync tick commits and pushes every file in the folder, each
  task's document with it, so a peer merges later edits to the task
- and only 'tasks' and the paths under it count as task paths

[test: the Tasks setting is off unless explicitly turned on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L64 ]
[test: ensurePageFolder creates the tasks folder once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L71 ]
[test: a sync tick creates the tasks folder only when the setting is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L80 ]
[test: a sync tick commits and pushes every file in the tasks folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L92 ]
[test: tasks paths are the folder and what is under it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/tasks.test.ts#L106 ]

## S6: Transform non-complient title to allow save of file @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

While adding task for 'Explore https://storytime.team/',
encountered system inability to save it.

remove non-complient chars so the task can be named.

Examples

| input                           | acceptable name        |
| ------------------------------- | ---------------------- |
| Explore https://storytime.team/ | Explore storytime.team |
| @@ do this  &&                  | do this                |
| _____do this____                | do this                |

## S7: Projects group tasks @v1 [proposed]

- Given: the Tasks tab, where each subfolder of 'tasks' is a project — a
  group of tasks — and "+ New project" sits beside "+ New task"
- When: the user creates a project
- Then: its folder is made with a page of its own, `project.md` beside its
  tasks, headed with the name as typed; the page is never listed, ordered
  or counted as a task, and no task can take its file name
- and the project's header in the sidebar shows its name and, once it is
  assigned, its owner's initials; clicking it opens the project's page
- When: the user assigns the project from its page's "Assigned" chip
- Then: the member's name is written on the page as its `**Assigned:**`
  line, as a task's is; the tasks in it keep their own assignees, someone
  else or nobody
- and the page has no Done button and no calendar chip, but says how many of
  its tasks are done, and its body describes the project
- and the project's ⋯ menu offers New task here, New project here, Rename
  and Delete: Rename renames the folder and the page's heading both, and a
  task's Move to project… lists the projects by name
- Otherwise: a folder made before projects had pages, or by hand, shows
  under its folder name as a title and gets its page the first time it is
  opened

[test: only a subfolder's project.md is a project's page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L55 ]
[test: a new project starts with its page, which is not listed as a task : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L66 ]
[test: a project is assigned on its page, and the listing names its owner : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L96 ]
[test: a project's page is not renamed, moved or deleted as a task, and no task takes its name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L117 ]
[test: renaming a project renames its folder and its heading, and deleting it counts only tasks : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L138 ]
[test: a folder made before projects gets its page the first time it is opened : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L174 ]
[test: the sidebar's project header follows its page's heading and owner : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L193 ]
[test: the tasks routes list projects and open a project's page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/taskProjects.test.ts#L214 ]

## S8: An app that had Tasks on installs it from the marketplace @v1 [proposed]

- Given: Tasks was on — in a folder's plugins, or by the Tasks switch from before plugins — and the app no longer has it built in (after 0.1.345)
- When: the app starts and finds Tasks is not installed
- Then: it installs Tasks from the SpecDriven marketplace, and Tasks is on where it was, with the tasks, their order, their projects and the Google Calendar switch as they were
- and it does so once: Tasks removed from Settings → Plugins stays removed, and the pages stay in the data folder
- and a start that cannot reach the marketplace, or finds no Tasks in it, installs nothing, says so in the log, and tries again next start
- and an app that never had Tasks on installs nothing: it is there to install from the marketplace, and a folder with tasks no longer switches it on by itself
- and the hosted app has Tasks from its image, on where it was
- and the demo installs it for a visitor to switch on

[test: Tasks on from when they were built in are installed, and only there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L242 ]
[test: a marketplace that cannot be reached, or a failed install, means another try next start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/retiredAutoInstall.test.ts#L122 ]
[test: a settings file with the old switches is rewritten as the profile on start, and works as it did : https://github.com/SpecDriven/specdriven-app/blob/main/tests/pluginProfile.test.ts#L73 ]
[test: the image takes them in where its workers look, and Excalidraw is one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imagePluginRelease.test.ts#L82 ]
[test: the routes list the tasks with their projects, save one, and leave with the plugin : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/plugin.test.ts#L49 ]
[test: the tab claims /tasks and Settings has its section while the plugin is mounted : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/plugin.test.ts#L69 ]
