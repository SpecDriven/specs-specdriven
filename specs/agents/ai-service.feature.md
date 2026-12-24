# AI service

One place where the model the app asks is set up, used by the app's own features and by its plugins (docs/ADR/0001-shared-services-for-plugins.md in the app's repository). Before it, Import from Jira/Wiki and Extract specs each remembered an agent in the browser, the task estimate asked Claude alone, and a plugin that wanted a model kept its own list.

What can answer is a connection: every agent plugin that answers a single question is one, and so is a model's own server added in Settings → AI (LM Studio, Ollama, Anthropic's API). What asks is a use, declared by the feature or plugin that asks. Settings → AI keeps one default and, where wanted, a pick for a use.

A plugin says in its manifest that it requires the service (`requires: { "ai": "1" }`, specs/app/plugins.feature.md "A plugin says which services it needs"); the app provides it in every folder.

## S1: Every agent that answers a question is a model to pick @v1 [proposed]

- Given: agent plugins are installed, and some of them answer a single question with no tools (Claude, Codex)
- Then: each of those is a connection of the AI service, named after its agent, in the agents' own order; an agent that only runs coding sessions is none
- When: the app or a plugin asks a model and nothing has been picked
- Then: the first connection whose agent is there answers, on the agent's own default model
- and the question reaches the agent as one turn — the instructions, the question, the schema the answer must fit, the folder it runs in and a deadline — with no session record

[test: with nothing picked the first agent that answers one-shot turns answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L101 ]
[test: an agent's connection is named after it, and a pick reads only when well formed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L311 ]

## S2: One default answers everything, and a use can be given its own @v1 [proposed]

- Given: each thing the app or a plugin asks a model for is a use with a name — "Estimate a task", "Import from Jira/Wiki", "Extract specs — draft the features", "Extract specs — regroup the folders", "Extract specs — link the tests"
- When: a default is picked in Settings → AI: a connection and, where wanted, one of its models
- Then: every use is answered by it — the task estimate too, which used to ask Claude alone
- When: a use is given a pick of its own
- Then: that use is answered by its pick and the others still by the default; taking the pick away puts it back on the default
- and the picks are kept on this device, in the settings file under the `ai` plugin — never in the specifications folder
- and a change is followed by the very next question, with nothing restarted

[test: every use follows the default, and a use with a pick of its own follows that : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L125 ]
[test: a change in the settings is followed at the next call, with nothing declared again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L153 ]
[test: the estimate asks the agent Settings → AI names, no longer Claude alone : https://github.com/SpecDriven/plugins/blob/main/plugins/tasks/test/estimate.test.ts#L165 ]
[test: with no agent named the import asks the one Settings → AI keeps for it, on its model : https://github.com/SpecDriven/plugins/blob/main/plugins/import-specs/test/importRoutes.test.ts#L247 ]

## S3: A pick whose agent is gone is passed over @v1 [proposed]

- Given: a use, or the default, names an agent
- When: the agent's command is no longer there, or its plugin was removed
- Then: the pick is passed over and the next one answers — the default after a use's own, then the first connection that can — on that connection's own model
- and the pick is kept, so the agent answers again once it is back
- When: nothing can answer at all
- Then: the use says so with the reason — "No model answers here — install an agent plugin such as Claude or Codex in Settings → Plugins, or add a model's own server in Settings → AI" — and whatever asked says it in its own words

[test: a pick whose agent is gone or cannot answer is passed over : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L182 ]
[test: a use says why when no model answers it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L200 ]

## S4: A use that needs tools is refused on a model that takes none @v1 [proposed]

- Given: a use says what it needs of a model — tools, say, for a chat that calls them — and an agent's single question takes no tools
- When: no connection here takes tools
- Then: the use is not answered and says "No model set up here takes tools — <use> needs one that does"
- When: a connection that does is there — a model's own server, or one a plugin adds
- Then: that use is answered by it, and the uses that need no tools still by the first agent
- When: the user picks a connection that takes no tools for that use
- Then: it is refused with "<connection> takes no tools — pick another model for <use> in Settings → AI" rather than quietly answered by another: the user picked it

[test: a use that needs tools is refused on an agent's one-shot turns, with the reason : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L211 ]

## S5: Settings shows the default and a row for each use @v1 [proposed]

- Given: Settings → AI, right before the agents' own sections
- Then: a Default row, and under it a row for each use, by name; each row has a menu of the connections — one that cannot answer now is marked "not available" — and, once an agent is picked, a menu of that agent's models, the same ones every other model menu offers
- and the Default's menu starts with "First that answers (<connection>)", a use's with "Default (<connection>)"
- and under a use's name: "Answered by <connection> · <model>", or in red the reason nothing answers it
- When: a menu is changed
- Then: the pick is saved at once and the rows say what answers now; a pick the server refuses — a connection that is not there, a model name that is no name — is said under the rows in the server's words, and nothing is kept
- and a field a plugin shows for its own use says the same, and follows a change made in Settings → AI with no reload
- Otherwise: with no connection at all the section says to install an agent plugin such as Claude or Codex, or to add a model's own server below; a pick whose connection has gone stays on show as "not installed" until it is changed

[test: the description lists the connections, the default and every use with what answers it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L241 ]
[test: the routes read the picks and keep them in the settings file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L395 ]
[test: a pick that names no connection here, or a model that is no name, is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L277 ]
[test: the routes answer for the service their host provides, and a refusal keeps its status : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L432 ]
[test: the section lists the default and a row for each use with what answers it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L129 ]
[test: the section says so where nothing answers, where the service is off, and while it loads : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L177 ]
[test: a row's words name who answers, the default and the first that answers : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L187 ]
[test: a pick whose connection is gone stays on show, and a model is offered for an agent only once it is picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L214 ]
[test: a menu in Settings → AI keeps its pick through the route, and null goes back to the default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L412 ]
[test: a refused pick is said under the rows in the route's words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L511 ]
[test: a plugin's own field asks the service once as it mounts and follows a change made elsewhere : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L433 ]

## S6: A dialog that asks a model starts on what Settings keeps @v1 [proposed]

- Given: Import from Jira/Wiki, Extract specs and Link tests each show the agent to ask and its model
- When: one of them opens
- Then: its fields start on the pick Settings → AI keeps for its use — the use's own, else the default — and on the first agent where nothing is kept or the kept agent is not offered here
- When: the user picks another agent or model in the dialog
- Then: the request names it, and it is kept in Settings → AI for that dialog's use — for Extract specs, for the drafting, the regrouping and the linking alike — so the dialog starts there next time, on any browser of this device
- and a run already under way goes on with the agent and model it was started with

[test: the dialog starts on the agent and model Settings → AI keeps for its use : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L319 ]
[test: a dialog whose use has no pick of its own starts on the default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L339 ]
[test: an agent picked in a dialog is kept for the dialog's use, not in the browser : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L526 ]
[test: the extract dialog's agent answers the drafting, the regrouping and the linking : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L539 ]
[test: the pick a call names comes before the ones kept, and its model goes with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L165 ]

## S7: An agent the browser remembered becomes the default once @v1 [proposed]

- Given: before Settings → AI, the dialogs remembered the agent picked last in the browser's storage, one memory for all of them
- When: a dialog opens in a browser that still holds one, and no default is set
- Then: that agent becomes the default in Settings → AI, when it is still offered, and the browser's memory is dropped
- Otherwise: with a default already set the memory is dropped and changes nothing

[test: an agent the browser remembered becomes the default once, and is forgotten there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L570 ]

## S8: The service is part of the app @v1 [proposed]

- Given: the service ships with the app and is there in every folder — a specifications folder and a code project alike
- Then: it is on no folder's plugin list and Settings → Plugins shows no row or switch for it, so nothing a user turns off takes the model away from Import, Extract specs or the task estimate
- and the picks are read and kept whatever plugins the folder has on

[test: the service is the app's own, on no plugin list and with nothing to switch off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L479 ]

## S9: Not in the demo, the hosted app or the read-only site @v1 [proposed]

- Given: the demo, a hosted worker or the read-only site, none of which asks a model on the machine it runs on
- Then: every use says it is not available there, nothing is asked, a pick is refused with 403, and Settings shows no AI section

[test: nothing is asked or set where the service is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L296 ]
[test: the hosted app sets nothing and says why : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiService.test.ts#L496 ]
[test: no server is added, asked or removed where the service is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L806 ]

## S10: A model's own server is a connection @v1 [proposed]

- Given: a model can be asked on its own server — an OpenAI-compatible one such as LM Studio or Ollama, or Anthropic's API — rather than through an agent
- When: a server is added in Settings → AI with what it speaks, its address, the model's name as the server names it and, where wanted, a name to show
- Then: it is a connection like an agent's, after the agents in every menu, named by the name given or else "<model> (<host>)", and it takes tools and holds an answer to a schema
- and one server and one model are one connection: the same server with another model is added as another
- and the address is kept as far as its path — no query, no trailing slash — and the connection says whether the server is outside this device
- and adding the same server and model again changes the one there rather than making a second
- Otherwise: an address that is no http or https url, a kind the app does not speak, or no model name is refused with the reason, and at most twenty servers are kept

[test: a model's own server is a connection that takes tools : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L479 ]
[test: an address is kept without what follows the path, and said to be outside this device when it is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L782 ]
[test: a server that does not read as one is refused, and at most twenty are kept : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L612 ]
[test: each kind of server has its client, and the kinds and their usual addresses are the form's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L738 ]

## S11: A server's key stays on this device @v1 [proposed]

- Given: a server that asks for a key
- When: the key is typed into the form with the server
- Then: it is kept in this device's secret store, apart from the settings file, which names the server and never the key
- and nothing the app sends the browser carries it: a kept server says only whether a key is held
- and adding the same server again with the key field left empty keeps the key there; a new key typed replaces it
- and a key goes only to the address it was typed with: a kept server whose address, or what it speaks, was changed in the settings file by anything but this form is asked without the key and says none is held, until a key is typed for it there
- When: the server is removed
- Then: its key is deleted with it, and the default or a use that named it goes back to what would answer otherwise

[test: a key is kept in the secret store and never said back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L507 ]
[test: a key goes only to the address it was typed with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L628 ]
[test: a server pointed elsewhere through the settings route is asked without the kept key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L667 ]
[test: the store keeps a server under an id of its own and its key apart, and hands a client both : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L707 ]
[test: removing a server forgets its key and the picks that named it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L561 ]
[test: a kept server says what it speaks, where it is and whether a key is held, never the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L260 ]

## S12: A chat turn with tools goes to a model's own server @v1 [proposed]

- Given: a plugin's chat declares a use that needs tools, and asks for a turn: the conversation so far and the tools the model may call
- When: the use is answered by a model's own server
- Then: the model's words arrive as it writes them, and the turn ends with the whole reply and the tools it asked to call, each with its arguments — put together from the pieces an OpenAI-compatible server sends them in
- and the plugin runs the tools and asks again with their results; the service keeps no conversation
- When: the use is answered by an agent, whose single question is no conversation
- Then: the turn is refused with "<connection> takes no conversation — pick another model for <use> in Settings → AI", and nothing is sent anywhere

[test: a chat turn goes to the connection the use is answered by, and an agent is refused it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L534 ]
[test: an OpenAI-compatible server answers a turn in words as they arrive : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L127 ]
[test: the functions a model calls arrive in pieces and are put together : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L147 ]
[test: a stream is read a data line at a time across the pieces it arrives in, and a schema is said in words : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L766 ]
[test: Anthropic's API answers a turn with its words and the tools it asked for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L266 ]

## S13: One answer from a server is held to its schema @v1 [proposed]

- Given: a use that asks one question whose answer must fit a schema — the task estimate, the import's proposal — answered by a model's own server
- Then: the server is asked to hold the answer to the schema itself, in the way its kind does
- When: the server answers that it takes no schema
- Then: the question is asked once more with the schema said in words, and the answer read as JSON out of what comes back
- When: the server refuses the key, does not know the model, or cannot be reached
- Then: the use answers with that as its error — that the server refused the key, that it does not know the model, that it could not be reached and whether it is running — and with what the server said, never with another connection's answer

[test: one answer is held to its schema by the server, and asked in words where the server takes none : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L222 ]
[test: one answer from Anthropic's API is held to its schema : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L324 ]
[test: a refused key is said as one, with what the server answered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L187 ]
[test: Anthropic's API refusing the key is said as one, and its models are listed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L360 ]
[test: a server lists its models, and a model it does not know is said : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L200 ]

## S14: A server is added, checked and removed in Settings @v1 [proposed]

- Given: Settings → AI, under the default and the uses: the servers kept, and a form to add one — what it speaks, its address, a key, the model's name, a name to show
- Then: each kept server says what it speaks, its address, its model, whether a key is kept and whether it is on this device or outside it
- and while an address is typed the form says which: "This server is on this device: nothing a use asks leaves it." or "This server is outside this device: what a use asks is sent to it."
- When: "List models" is pressed
- Then: the server is asked for its models with the address and key in the form, the model field offers them, and an empty one takes the first
- When: "Add" is pressed
- Then: the server is kept, shows among the kept ones and in every menu of connections, and the model, name and key fields are emptied
- When: "Check" is pressed on a kept server
- Then: its model is asked to call a tool, and the row says whether it did — "…answered and called the tool: it can be given the uses that need tools." — or that it answered in words and another model is needed for those uses; a server that fails says what it answered
- When: "Remove" is pressed
- Then: the server goes from the list and the menus
- Otherwise: with no agent installed the form is still there, so a model's own server can be the only connection

[test: a server is checked by asking its model to call a tool : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L580 ]
[test: a check asks the model for one tool call and reads whether it came : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L756 ]
[test: a server's models are listed before it is kept, and with the kept key after : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L599 ]
[test: the routes add, list, check and remove a server, and a failing server answers with what it said : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L826 ]
[test: the form says whether what a use asks would leave this device : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L272 ]
[test: with no agent installed the section still offers to add a server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L283 ]
[test: a server is added with its key from the form, checked and removed through the routes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L457 ]

## S15: An Anthropic server is handed to Claude Code where it is picked for it @v1 [proposed]

- Given: Claude Code (specs/agents/claude.feature.md) asks Anthropic's API through its own client, so it needs a server's address and key rather than an answer
- and its use, "Claude Code", needs a server that speaks Anthropic's API and is answered only by a pick of its own — never the default, never the first that answers
- When: nothing is picked for it
- Then: its row says "Not set — Claude Code's own sign-in", in grey, and its menu starts with "Claude Code's own sign-in" and offers only the Anthropic API servers kept below
- and no server and no key is handed to it, whatever the default is
- When: an Anthropic API server is picked for it
- Then: its address, its key and the model — the one the pick names, else the server's own — are handed to the plugin, on this device only, and never sent to the browser
- When: what is picked is an agent or a server that speaks no Anthropic API
- Then: the row says in red "<connection> is no Anthropic API server — pick another model for Claude Code in Settings → AI", and nothing is handed over
- and a use that follows the default is never handed a server's key, even the default's

[test: an Anthropic server picked for a use of its own is handed to the caller with its key, and nothing else is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiEndpoints.test.ts#L534 ]
[test: a use answered only by its own pick says what is done without one, and offers only what can answer it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/aiSettings.test.tsx#L199 ]
