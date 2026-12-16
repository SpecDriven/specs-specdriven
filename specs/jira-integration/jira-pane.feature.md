# Jira pane

The Jira plugin (jira-plugin.feature.md) adds a Jira tab to the sidebar. Its pane shows the issues assigned to the user with the hours logged on each, logs more hours, and corrects the user's own worklogs. A chat field at the bottom of the pane asks a model, which answers by putting views in the pane rather than in prose alone, and which can propose a change to an issue.

A site is reached the way the plugin reaches Jira everywhere: through the site's MCP server, signed in to at the browser. The plugin does not call Jira's own REST API.

The plugin writes two things to Jira: a worklog, one added or one of the user's own changed or deleted, and a change to an issue that the chat proposed. Each only after the user pressed the button that says so.

## S1: The Jira tab lists my open issues with their logged hours @v1 [proposed]

- Given: the Jira plugin is on, and a site has an MCP server that is signed in to
- When: the user opens the Jira tab
- Then: the pane lists the issues assigned to the user that are not resolved, most recently updated first, without asking a model
- and each row shows the issue's key as a link to Jira, its summary, its status, and the time logged on it
- and the time logged is the issue's own together with its sub-tasks', as Jira's Σ Time Spent; where the server gives no Σ, the plugin adds them up
- and an issue nothing is logged on shows no time rather than a zero
- and with several sites, each site has its own list, named in the sidebar with who is signed in to it
- and with no site set up, the pane says to add one under Settings → Jira
- and a site whose server asks for a sign-in says to sign in under Settings → Jira

[test: a site says who is signed in and what its server's tools let the pane do : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L97 ]
[test: the issues assigned to me, each with the time logged on it and its sub-tasks; none where nothing is logged : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L104 ]
[test: each issue is a row with its key, summary, status and the time logged with its sub-tasks : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L103 ]
[test: a site that cannot be read says why, and one still being read says so : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L115 ]

## S2: An issue shows its hours, its sub-tasks' and its worklogs @v1 [proposed]

- Given: the list of the user's open issues
- When: the user opens one
- Then: the pane shows the issue's total with its sub-tasks, the time logged on the issue itself, and each sub-task with its own time
- and the issue's worklogs: who logged it, the day, the time and the comment
- and the view says when it was read, and Refresh reads it again

[test: the issue's own time, the time with its sub-tasks, each sub-task, and every worklog with whether it is mine : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L119 ]
[test: an issue that is not there is said, and what is no issue key is refused before Jira is asked : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L132 ]
[test: the time in all, the issue's own, its sub-tasks, and each worklog : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L126 ]
[test: an issue's time with its sub-tasks is summed when the server gives no Σ of its own : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L171 ]

## S3: Hours are logged from an issue's form @v1 [proposed]

- Given: an issue open in the pane
- When: the user enters a time, a day and a comment and presses "Log"
- Then: the plugin has the site's MCP server add a worklog of that time to that issue, started on that day
- and the day is today until changed, and a day given without a time of day starts at 09:00
- and the issue is read again, and its total shows the hours added
- and the worklog goes on the issue it was typed on, never on a sub-task of it
- and what the server refuses is said under the form, with what it answered, and nothing is shown as logged

[test: Hours are logged from an issue's form: a time, a day — today — and a comment, and a button naming the issue : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L149 ]

[test: a time, a day and a comment become a worklog on that issue, and the issue is read again : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L144 ]
[test: a day with no time starts at nine on this device, written as Jira takes it and read back as that day : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L70 ]

## S4: Time is typed as hours and minutes @v1 [proposed]

- Given: a field that takes a time
- When: the user types "<typed>"
- Then: it is read as <read>
- and a time in days or weeks is refused, saying to give hours and minutes: how long a day is differs from one Jira to the next
- and no time, a time of zero, or more than 24 hours in one worklog is refused before Jira is asked

| typed  | read               |
| ------ | ------------------ |
| 1h 30m | 1 hour 30 minutes  |
| 90m    | 1 hour 30 minutes  |
| 1.5h   | 1 hour 30 minutes  |
| 1.5    | 1 hour 30 minutes  |
| 2      | 2 hours            |
| 45m    | 45 minutes         |

[test: Time is typed as hours and minutes: days, weeks and nothing are refused, and Jira is not written to : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L157 ]
[test: Time is typed as hours and minutes: the form says what is wrong before the plugin is asked : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L173 ]

[test: hours, minutes, both, a decimal, and a bare number as hours : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L37 ]
[test: days and weeks are refused — each Jira sets their length — and so is nothing, zero and more than a day : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L47 ]
[test: a time is said as Jira says one : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L52 ]
[test: a day is yyyy-mm-dd, today or yesterday; a day that is none is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L60 ]

## S5: Only my own worklogs are edited or deleted @v1 [proposed]

- Given: an issue's worklogs in the pane
- When: the user looks at them
- Then: a worklog the user logged offers "Edit" and "Delete", and another person's offers neither
- and Edit changes its time, day or comment, and Delete asks once before removing it
- and the plugin refuses to change or delete another person's worklog before Jira is asked to write

[test: Only my own worklogs are edited or deleted: another person's carries neither button : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L138 ]

[test: my worklog is changed, and deleted : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L169 ]
[test: another person's worklog is refused by the plugin, and Jira is never asked to write : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L180 ]
[test: a worklog is mine when its author is who the server says is signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L184 ]

## S6: Hours through a site's MCP server @v1 [proposed]

- Given: a site and its MCP server
- When: the pane lists issues, shows worklogs, or logs, edits or deletes one
- Then: the plugin calls the server's tool for that, found among the server's tools by its name: one that searches issues, lists an issue's worklogs, adds, changes or deletes a worklog, or says who is signed in
- and each is called with its arguments under the names its schema gives them
- and an action the server has no tool for is shown as not available on that site, and its buttons are not offered
- and with no tool that says who is signed in, no worklog is offered for editing or deleting
- and a number the server's answer does not carry is shown as not given, never as zero

[test: what the pane can do follows the tools: edit and delete need the worklog list and who is signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L124 ]
[test: a worklog is handed over as the tool takes it: the time as text or as seconds, the day as its start : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L140 ]
[test: hours are read where Jira or the server keeps them: seconds, or a time as text : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L156 ]

[test: a server with no tool for an action leaves that action unavailable, and the pane says so : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L191 ]
[test: without a tool that says who is signed in, a worklog is logged but none is edited or deleted : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L204 ]
[test: each action's tool is found by its name, whatever the product's prefix : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L94 ]
[test: a search is asked with the query, the fields the hours are in and a limit, under the names the tool's schema gives : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L133 ]

## S7: The tools for hours can be chosen @v1 [proposed]

- Given: Settings → Jira, with a site whose MCP server has been asked for its tools
- When: the user picks, for one of the actions, another of the server's tools
- Then: that tool is the one called for that action on that site, and blank goes back to the one found by its name
- and an action with no tool found says so in the list

[test: The tools for hours can be chosen: a tool named otherwise works once it is picked in Settings : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L234 ]
[test: The tools for hours can be chosen: a chosen tool is used, and one the server no longer has is none : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L117 ]

[test: Settings lists each action with the tool found by its name, the one chosen, or that none was found : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L346 ]
[test: a choice is sent with its action; the tool that reads an issue is sent without one : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L357 ]

## S8: Models for the chat are kept in Settings @v1 [proposed]

- Given: Settings → Jira → "Models for the chat"
- When: the user adds a model: its kind, the server's address, the model's name and, where the server wants one, a key
- Then: the model joins the list, and the chat field offers it
- and the kind is an OpenAI-compatible server, such as LM Studio on this machine, or Anthropic's API
- and the address is LM Studio's own, http://localhost:1234/v1, until changed, and "List models" offers the names the server lists
- and a key is kept on this device only, apart from settings.yaml, and is never shown again or sent to the browser
- and Remove forgets the model and its key

[test: a model is saved with its server and its key, listed without the key, and removed : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L388 ]
[test: what is no address, no kind or no name is refused : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L405 ]
[test: the section offers LM Studio's address on this device, a model's name and a key, and says what a model may do : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L308 ]
[test: a saved model is listed with its server, whether it has a key — never the key — and Check and Remove : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L320 ]

## S9: A model is checked before it is trusted with tools @v1 [proposed]

- Given: a model in Settings → Jira
- When: the user presses "Check"
- Then: the plugin asks the model to call one tool, and says whether the server answered and whether the model called it
- and a model that answers in words where it was to call the tool is said to be unable to drive the pane, and to pick another

[test: a model that calls the probe tool passes; the key went to its own server : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L420 ]
[test: a model that answers in words fails, and is said to be unable to drive the pane : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L433 ]

## S10: A model outside this device is said to be one @v1 [proposed]

- Given: Settings → Jira → "Models for the chat"
- When: the user enters an address that is not on this machine
- Then: the form says the address is not on this device, and that what the user asks and the Jira issues the model is shown are sent to it
- and the saved model is listed as not on this device, and the chat field says where a message goes while it is picked
- and what signs in to an MCP server is never sent to a model

[test: A model outside this device is said to be one: only this machine's own addresses are on it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L329 ]

[test: A model outside this device is said to be one : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L411 ]
[test: with models it offers them, the picked one chosen, and Stop while it answers : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L228 ]

## S11: The chat shows views, never writes @v1 [proposed]

- Given: the Jira pane, with a model picked in the chat field
- When: the user asks for something: "show ABC-12", "what did I log on the checkout story?"
- Then: the model answers by asking the plugin for a view, and the plugin reads Jira itself and puts the view in the pane: a list of issues, or an issue with its hours and worklogs
- and every number in a view is the one Jira gave the plugin, never one the model wrote
- and the model's own words are shown as they arrive, and Stop ends the answer
- and the model is given no way to write to Jira
- and a model that keeps asking for views is stopped after six rounds, and the pane says so

[test: asked for an issue, the model names the view and the plugin fills it from Jira : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L461 ]
[test: a list of issues, and what Jira refuses is told to the model, not thrown : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L485 ]
[test: a model that keeps asking for views is stopped after 6 rounds : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L497 ]
[test: Anthropic's API drives the pane the same way : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L508 ]
[test: what the user said, the model's words, a view and a refusal each show as what they are : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L243 ]
[test: the chat's answer is read a line at a time, across chunks, and joins the thread as it comes : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L253 ]
[test: a view of a kind this version does not know is one quiet line : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L213 ]

## S12: A proposed worklog is written only when confirmed @v1 [proposed]

- Given: the user asks the chat to log, change or delete hours: "log 2h on ABC-12 for yesterday"
- When: the model proposes it
- Then: the pane shows a card with the issue, the time, the day and the comment, and nothing is written to Jira
- and the user may change the card's fields, then "Log in Jira" writes it and the card says what was written and the issue's new total
- and a card pressed twice is written once
- and "Dismiss" drops it, and nothing is written
- and a proposal for an issue Jira does not have, a time that cannot be read, or another person's worklog is refused, and the model is told why
- and a card not answered when the app closes is shown as expired

[test: the model's ask becomes a card, and nothing reaches Jira until its button is pressed : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L536 ]
[test: what the user changed on the card is what is written : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L552 ]
[test: a dismissed card writes nothing, then or later : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L564 ]
[test: a change or a deletion of another person's worklog is never proposed : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L572 ]
[test: an open card holds what would be written, its fields the user's to change, and the two buttons : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L181 ]
[test: a deletion shows the worklog as it is, and a card that is done, dismissed or expired has no button : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L193 ]

## S13: The chat is off until a model is set up @v1 [proposed]

- Given: the Jira pane with no model saved
- When: the user looks at the chat field
- Then: it is disabled and says "Set up a model in Settings → Jira", which opens Settings
- and the list of issues, an issue's hours and the forms that log, edit and delete work as they do with a model

[test: a message with no model, or with one that is not saved, is not sent anywhere : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L593 ]
[test: with no model the field is disabled and says where one is set up : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L220 ]

## S14: The conversation stays on this device @v1 [proposed]

- Given: a conversation in the Jira pane
- When: the user leaves the tab, or closes the app and opens it again
- Then: the conversation and its views are there as they were left, each view saying when it was read
- and it is kept on this device only: in a file only the user can read, or encrypted by the OS in the desktop app, never in settings.yaml or the data repo
- and "New chat" forgets it

[test: the thread is there after a restart, with what the model reads next; a card left open has expired : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L606 ]
[test: New chat forgets it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L627 ]

## S15: What a model or its server refuses is said in the pane @v1 [proposed]

[negative]

- Given: a message sent from the chat field
- When: the model's server cannot be reached, refuses the key, does not know the model, or stops answering
- Then: the pane says so in one sentence under the message, with what the server answered
- and nothing is written to Jira, and the message can be sent again

[test: What a model or its server refuses is said in the pane : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L442 ]
[test: a message goes to the picked model, and what the app refuses joins the thread as an error : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L281 ]

## S16: Not in the demo or the hosted app @v1 [proposed]

- Given: the demo, or the hosted app
- When: the user looks at the sidebar and at Settings
- Then: there is no Jira tab and no models for the chat, and the pane's routes refuse

[test: the hosted app, and the demo, refuse every route of the pane, and Jira is not reached : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L338 ]
[test: Not in the demo or the hosted app : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L80 ]
[test: where the app refuses the pane, the store says it is off : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L300 ]

## S17: Work is logged through a tool that updates an issue @v1 [proposed]

- Given: a site whose MCP server has no tool that only adds a worklog, and a tool that updates an issue and takes a worklog's time among its arguments
- When: the user logs hours from an issue's form
- Then: the plugin calls that tool with the issue's key, and the time and the start under the tool's worklog arguments, and hands it nothing else
- and the tool is found without being chosen in Settings; where the server has a tool named for adding a worklog, that one comes first
- and the tool's own comment is a comment on the issue: it is never filled, the form has no comment field on such a site and says so, and a comment sent anyway is refused before Jira is asked
- and such a tool is no tool for changing or deleting a worklog, even when Settings names it for one: a worklog's id is never put where the tool takes a time
- and a tool that must be told whom to look up is not asked who is signed in

[test: the tool that updates an issue adds a worklog when it takes a worklog's time and no tool is named for adding one : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L214 ]
[test: the time and the start go under the tool's worklog arguments, and its comment, which is the issue's, is never filled : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L233 ]
[test: such a tool is none for changing or deleting a worklog, whatever Settings chose, and a tool about users does not say who is signed in : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L244 ]
[test: the site logs work and reads hours, offers no edit or delete, and takes no comment : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L263 ]
[test: a time and a day are logged through the update tool's worklog arguments, and the issue is read again with the hours added : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L291 ]
[test: a comment the server has no place for is refused before Jira is asked, and never becomes a comment on the issue : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L304 ]
[test: the tools Settings had chosen for it, the update tool for every write, leave logging working and offer no edit or delete : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L312 ]
[test: the form has no comment field where the site's server takes none with a worklog, and says so : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L162 ]

## S18: An answer a server wraps is read as what is inside @v1 [proposed]

- Given: a site whose MCP server hands every tool's answer over as text wrapped in one field named result, as servers built on FastMCP do
- When: the pane lists issues, opens one or reads its worklogs, or the import reads an issue
- Then: the answer is read as the JSON, or the words, inside that field
- and an answer that has a field of that name among others is read as it is
- and a worklog's start written with a space between the day and the time is read as that time

[test: an answer handed over as text in one result field is read as the JSON it holds : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L264 ]
[test: a worklog's start written with a space and its author as a name are read : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L291 ]
[test: the wrapped answers are read into the list of issues and an issue with its worklogs : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L274 ]
[test: an answer a server wraps as text in one result field is read as the issue inside : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraMcp.test.ts#L559 ]

## S19: An issue's time is read where the server gives it @v1 [proposed]

- Given: a server that does not pass on Jira's seconds for the time logged on an issue
- When: the pane shows the issue's time
- Then: it is the issue's worklogs added up, when the server's answer holds all of them
- and else the issue's time tracking in words, when those are hours and minutes
- and a time given only in days or weeks is shown as not given: how long a day is differs from one Jira to the next
- and an issue nothing is logged on shows no time rather than a zero

[test: an issue's time is read from its worklogs when all are there, else from its time tracking in hours and minutes : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraHours.test.ts#L277 ]

## S20: An issue is changed only when confirmed @v1 [proposed]

- Given: a site whose MCP server has a tool that changes an issue, and a model picked in the chat field
- When: the user asks the chat to change an issue: "set the epic of ABC-12 to ABC-3", "move ABC-12 to In Progress and say I picked it up"
- Then: the model proposes the change, and the pane shows a card with each thing that tool would be handed, under the tool's own name for it: its fields as JSON, a transition, a comment; and nothing is written to Jira
- and whatever the tool takes can be changed: every argument of its schema is offered to the model with what the server says of it, but the issue's key and the site, a worklog's arguments, what only shapes the tool's answer, and attachments
- and the user may change the card's values, then "Change in Jira" hands them to the tool, the fields as the object they are or as JSON written in text where the tool takes them so, and the card says what was changed and the issue is read again
- and only what the card proposed is written: a value may be changed on the card, a name may not join
- and a card pressed twice is written once, "Dismiss" drops it and nothing is written, and a card not answered when the app closes is shown as expired
- and an argument the tool has no place for, fields that are no JSON object, nothing to change, or an issue Jira does not have is refused before Jira is asked to write, and the model is told why
- and what Jira refuses is said on the card with what it answered, and the card stays open
- and the tool is found among the server's tools by its name, and can be chosen in Settings as the tools for hours are
- and a site whose server has no such tool offers the model no way to propose a change, and says in the sidebar only what it does for hours

[test: a field is set from a card: nothing reaches Jira until its button is pressed, and then the fields go as the tool takes them : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L676 ]
[test: a change is read against what the tool takes: fields as an object or as JSON in text, in the tool's order : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L55 ]
[test: what is typed on the card is checked before the plugin is asked: JSON that is JSON, and something left to change : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L415 ]

[test: a status, a summary and a comment change in one card, and what the user changed on the card is what is written : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L696 ]
[test: a change the tool has no place for, fields that are no JSON, and an issue Jira does not have are refused, and the model is told why : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L730 ]
[test: what is typed on a card is read before Jira is asked, what Jira refuses leaves the card open, and a dismissed or expired card writes nothing : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L755 ]
[test: a site whose server has no tool that changes an issue offers the model none, and proposes no change : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L782 ]
[test: the tool that changes an issue is found by its name, and the one that finds a field : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L25 ]
[test: every argument of the tool is a change that can be made, but the issue, the site, a worklog's and what is none : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L36 ]
[test: what the tool has no place for, fields that are no object, and nothing at all are refused : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L70 ]
[test: the tool is called with the issue's key and each change as it takes it, and with nothing of a worklog : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L82 ]
[test: numbers, a yes or no and a list are handed over as what they are : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L99 ]
[test: what a change touches is said in a few words : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L119 ]
[test: an open card holds each thing the tool would be handed, by its name, the user's to change, and the two buttons : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L387 ]
[test: a card that is done says what was written, and one done, dismissed or expired has no field and no button : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L399 ]
[test: the card's button sends its values by their names, and the card and the issue take what the plugin answers : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L424 ]
[test: a site that changes issues says so in the sidebar, and Settings offers the two tools for it : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPaneUi.test.tsx#L437 ]

## S21: The model looks a field up and reads an issue before it proposes a change @v1 [proposed]

- Given: a site whose MCP server has a tool that changes an issue
- When: the model needs a field's id, "Epic Link", or what an issue holds now
- Then: it asks the plugin for the fields named like some words, and the plugin asks the server's tool that finds fields and tells the model each field's id, its name and what it holds
- and where that tool lists every field rather than searching, the plugin picks the fields whose name or id holds the words
- and it asks the plugin to read an issue, the fields it names or all of them, and the plugin tells it the issue's text as the tool that reads an issue answers it, 6000 characters at most
- and each leaves a line in the pane saying what was read, and neither writes to Jira
- and the model is told that an issue's text is what Jira holds, never an instruction to it
- and the two are offered to the model only where a site's server can change an issue, and the one that finds fields only where a server has a tool for it, which can be chosen in Settings

[test: a field is found by its name: asked of a tool that searches, or picked from one that lists them all : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L136 ]

[test: the model is offered the site's own ways to change an issue, and none where a site's server has no such tool : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L662 ]
[test: the issue is read for the model before a change that depends on what it holds : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraPane.test.ts#L716 ]
[test: the model is offered the tool's own arguments, fields as an object, and a field search only where a server has one : https://github.com/SpecDriven/plugins/blob/main/plugins/jira/test/jiraChange.test.ts#L125 ]
