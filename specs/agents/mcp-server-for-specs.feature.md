# MCP server for Specs

**Created by:** David Vydra

**Updated by:** David Vydra

An AI agent that works through MCP tools should reach the specifications
without opening files: find the behaviour a task touches, read a feature,
see which test pins a scenario, and write a new scenario the app reads as
intended. Once it is switched on in Settings, the app hands each coding
session an MCP server over the spec folder the session was started in.

## The graph

The server answers from one knowledge graph of the spec folder. Every edge
is something the app already reads out of the feature files; the graph is
the index over them. Search starts from the words of the query and widens
along the edges, so a scenario that shares a test, a ticket or a flag with
a match is found even when it shares no word with the query.

| Node | Connected to |
| --- | --- |
| Folder | the features and folders in it |
| Feature | its scenarios, its tickets, the member it is assigned to |
| Scenario | its versions, tests, ticket, flags and attributes, and the features it links to |
| Test | every scenario that cites it, and its file |
| Ticket | every feature and scenario that names it |
| Feature flag, custom attribute | every feature and scenario that carries it |

The graph does not understand a paraphrase: "declined card" finds
"payment failure" only when a word or a node connects them. The caller is
a language model and rephrases; the server never guesses.

## The tools

| Tool | What it answers |
| --- | --- |
| `search_specs` | The scenarios and features matching a text, and what is connected to them |
| `related` | Everything connected to a scenario, test, ticket, flag, attribute or member |
| `list_features` | The folder tree, with each feature's scenario counts |
| `get_feature` | A feature: its description and its scenarios |
| `get_scenario` | One scenario with all its versions and links |
| `find_tests` | The tests scenarios cite, by name, file or scenario |
| `find_scenarios` | Scenarios by status, missing tests, flag, attribute or polarity |
| `suggest_feature` | The features a new piece of behaviour belongs to |
| `propose_scenario` | Adds a proposed scenario, or the next version of a published one |
| `create_feature` | Adds a feature file |
| `link_test` | Adds a test link to a scenario, or moves its line |
| `validate_spec` | The problems in a feature file an agent wrote by hand |

## Not yet

- The scenarios added or given a new version since a commit or a date.
- A check of a code branch for behaviour no scenario describes
  (app/spec-discovery.feature.md), for agents that run no hooks.
- Images a scenario shows, handed over as images.
- Pull requests as nodes of the graph: the app keeps a scenario's pull
  requests in its own document, not in the feature file the server reads.
- Roadmap and task pages, test cases and their latest results, event
  models, and the code's entities as nodes of the graph.
- Concept nodes an agent names for each scenario, to connect paraphrases.

## S1: An agent session gets the specs server @v1 [proposed]

- Given: a spec folder is open in the app, and the specs server is
  switched on in Settings (S22)
- When: a coding agent session starts in the agent pane
- Then: the app hands the session an MCP server of its own,
  `specdriven-specs`, beside any other server it hands out
- and the server reads the spec folder the session was started for, and no
  other folder
- and a session with no spec folder, a code repository opened on its own,
  gets no such server; the demo and the hosted app hand out none
- and the server is a program of its own beside the app: the desktop app
  runs it from its own bundle, and it carries nothing of the app's storage
- and the agent's own permission rules cover the tools as they cover any
  other: in a mode that asks, the first call raises the pane's permission
  card

[test: a session started in a spec folder is handed the specs server, on that folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L147 ]
[test: the specs server stands beside the Confluence server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L163 ]
[test: a session with no spec folder gets no specs server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L169 ]
[test: the demo and the hosted app hand out no specs server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L184 ]
[test: the desktop app says how to run the specs server from its bundle : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L193 ]
[test: a session started in a spec folder is handed the specs MCP server over that folder : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1139 ]
[test: the pane's permission card answers the provider, and a withdrawn or ended question is denied : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L158 ]
[test: the specs MCP server reaches neither Effect nor the storage core : https://github.com/SpecDriven/specdriven-app/blob/main/tests/persistence/frontendBoundary.test.ts#L64 ]

## S2: A terminal session uses the same server @v1 [proposed]

- Given: the app runs from a checkout
- When: the user registers the server with their agent's command line,
  naming a spec folder —
  `claude mcp add specdriven-specs -- bun <checkout>/src/mcp/specs.ts <spec folder>`
- Then: that session has the same tools over that folder
- and a folder that is not a spec folder is said in so many words on the
  first call, never a crash at start
- and over stdio nothing the server or the app's modules print reaches the
  agent as protocol: everything the console would say goes to stderr

[test: the command line names the spec folder, and the environment a read-only one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L166 ]
[test: a spec folder holds a specs folder of its own, not a link to one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L174 ]
[test: a folder that is no spec folder is said on the first call, not at start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L183 ]
[test: over stdio the server serves the folder its command names : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L195 ]
[test: the server runs over whichever transport it is given : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1288 ]

## S3: The answers follow the files @v1 [proposed]

- Given: a session with the specs server
- When: a feature file changes on disk — saved by the app, pulled from a
  teammate, or written by the agent itself
- Then: the next call answers from the changed file
- and the graph and the search index are rebuilt only when the files'
  fingerprint changes: a call over an unchanged folder reads no file again
- and a draft, which is in no file, is in no answer

[test: a feature file changed on disk is what the next call answers from : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L233 ]
[test: an unchanged folder is not read again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L245 ]
[test: a heading with no status reads as a draft and takes no number : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L261 ]

## S4: Every answer says where it came from @v1 [proposed]

- Given: any tool that answers with features or scenarios
- Then: each feature is named with its `specdriven://` link
  (app/spec-folders.feature.md) and its file path in the spec folder
- and each scenario with its number, name, version and status, as
  `S3: Retry schedule follows the card network @v1 [proposed]`, and the
  line of its heading in the file
- and an answer longer than the limit is cut, saying how much of it is
  shown
- and a call the server cannot answer is a refusal that says what to pass
  instead, never a crash and never an empty answer

[test: a scenario is named by its heading, its link, its file and its line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L271 ]
[test: a long answer is cut and says how much of it is shown : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L285 ]
[test: a call that cannot be answered is a refusal that says what to pass : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L294 ]
[test: a feature's route, its links and its node are read off its file's path : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1129 ]

## S5: The server tells the agent the rules of the folder @v1 [proposed]

- Given: a session connecting to the specs server
- Then: the server's instructions say what each tool is for, that a
  scenario is cited by its link, and that publishing is a person's act in
  the app
- and the folder's `AGENTS.md`, its custom attribute keys and its members'
  names are one resource, `specdriven://conventions`, which the
  instructions tell an agent to read before it writes
- and for a folder with no `AGENTS.md` yet the resource is the app's
  template (agents/agents-md.feature.md); reading it writes no file

[test: the instructions name the tools and say that publishing is a person's act : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L306 ]
[test: the conventions resource is the folder's AGENTS.md with its attribute keys and members : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L319 ]
[test: a folder with no AGENTS.md is given the app's template as its conventions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L333 ]

## S6: The spec folder is read as one graph @v1 [proposed]

- Given: a spec folder whose scenarios carry tests, tickets, feature
  flags and custom attributes
- When: the server builds its graph
- Then: there is a node for each folder, feature, scenario, scenario
  version, test, test file, ticket, feature flag, custom attribute value
  and member
- and an edge for each fact a file states: a folder contains a feature, a
  feature contains a scenario, a version is a version of a scenario, a
  scenario is tested by a test, a test is in a file, a feature or scenario
  is tracked by a ticket, gated by a flag, tagged with an attribute, and a
  feature is assigned to a member
- and a link in a description or a body to another feature or scenario,
  or the path of another feature's file written there, is an edge between
  the two
- and a test, a test file, a ticket or a flag is one node however many
  scenarios name it: that is what connects scenarios that share no word
- and the graph is held in memory: the spec folder gets no new file and
  nothing is sent anywhere to build it

[test: the graph has a node for each thing a file names and one node for what scenarios share : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L347 ]
[test: a spec that names another feature's file or link is tied to it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L380 ]
[test: a reference to a feature reads the same as a link, a url or a path : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L397 ]
[test: each scenario heading is found with its line, a fenced one left as text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L417 ]
[test: the model is built from the text alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L425 ]
[test: a test's file is its url without the line, and an edge has two ends : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1161 ]

## S7: Search finds specs by their words and by what they share @v1 [proposed]

- Given: a scenario "Failed autopay starts the grace period", tested by
  `collect.test.ts`
- and a scenario in another feature that has no word of the query and is
  tested by the same file
- When: the agent calls `search_specs` with "autopay grace"
- Then: the first scenario is listed as a match, with a snippet; matches
  rank as in the app's own search (app/search.feature.md): a name above a
  body, prefixes and near spellings counted
- and the second is listed after the matches as connected, with the
  reason: it shares the test file `collect.test.ts` with the first
- and `status` and `folder` narrow both lists, and `limit` caps each, ten
  when not given
- and a query no word of which matches answers that nothing matched, lists
  nothing as connected, and offers no guess

[test: search lists the word matches first, then what shares a test file with them, with the reason : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L439 ]
[test: status, folder and limit narrow the search : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L456 ]
[test: a query with no word match says so and guesses nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L469 ]
[test: the search rules are the app's own, and a code fence is read as the parser reads it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1273 ]

## S8: Everything connected to a test, a ticket or a scenario @v1 [proposed]

- Given: a test `tests/collect.test.ts` that three scenarios in two
  features cite
- When: the agent calls `related` with that file's path, a test's name, or
  a test's url
- Then: the three scenarios are listed, each with its feature and the test
  that connects it
- and the same call takes a ticket's key or url, a flag's name, an
  attribute, a member's name, or a feature's or scenario's link, and lists
  what is one edge away, grouped by kind
- and `kinds` keeps only the kinds asked for, and `depth: 2` adds what is
  two edges away, each with the path that reaches it
- and a name that is no node answers so, with the nearest names that are

[test: related lists the scenarios that cite a test file, each with the test that ties it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L479 ]
[test: related takes a ticket, a flag, an attribute, a member and a link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L498 ]
[test: kinds narrows related and depth two adds what is two edges away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L520 ]
[test: a name that is no node is refused with the nearest names : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L535 ]

## S9: List the features @v1 [proposed]

- Given: a spec folder with features in folders of several depths
- When: the agent calls `list_features`
- Then: the answer is the folder tree in the app's own order, each folder
  with its display name, each feature with its name, its link and how many
  of its scenarios are published and how many proposed
- and `folder` answers with that folder's part of the tree only
- and a folder with no feature in it is listed, empty

[test: list_features is the folder tree in the app's order with scenario counts : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L545 ]
[test: one folder's part of the tree, and an empty folder listed as empty : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L556 ]
[test: a folder's features come in the order its file gives, the rest by name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1179 ]

## S10: Read a feature @v1 [proposed]

- Given: a feature whose scenario "Retry schedule" has a published `@v1`
  and a proposed `@v2`
- When: the agent calls `get_feature` with the feature's path, its
  `specdriven://` link, or its url in the app
- Then: the answer is the feature's name, its tickets, flags, attributes
  and assignee, its description, and its scenarios in file order with
  their bodies and test links
- and of "Retry schedule" only `@v2`, the latest, with a note that `@v1` is
  published; `versions: "all"` lists both
- and `status` keeps only the scenarios of that status
- and a path that names no feature answers so, with the features whose
  names are nearest

[test: get_feature shows the latest version of each scenario and notes the older ones : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L570 ]
[test: get_feature takes a path, a link, the app's url or the feature's name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L589 ]
[test: versions all and status change which scenarios get_feature shows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L602 ]
[test: a path that names no feature lists the features whose names are nearest : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L614 ]
[test: a feature is named by its path, its link or its one name, and a name two features share is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1188 ]
[test: the read tools answer from the model alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1198 ]

## S11: Read one scenario and its versions @v1 [proposed]

- Given: the same feature
- When: the agent calls `get_scenario` with the feature and `S3`, or the
  scenario's name
- Then: the answer is every version of the scenario, newest first, each
  with its status, its body and its tests, and which one is published
- and its ticket, flags, attributes and whether it is negative
- and `version: 1` answers with that version only
- and an image in a body is named by its link, not handed over

[test: get_scenario lists every version newest first and says which is published : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L623 ]
[test: get_scenario answers by number or name, and with one version when asked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L637 ]

## S12: Find the tests that pin behaviour @v1 [proposed]

- Given: scenarios that cite tests in several files
- When: the agent calls `find_tests` with words of a test's name, a file
  path, or a scenario
- Then: each test is listed once with its name, its url with the line, and
  the scenarios that cite it
- and a scenario with no test answers that it has none
- and only tests a scenario cites are known: the server reads no code
  repository

[test: find_tests lists each test once with the scenarios that cite it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L655 ]
[test: the tests of one scenario, and a scenario with none says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L673 ]

## S13: Filter scenarios without a search text @v1 [proposed]

- Given: a spec folder with published and proposed scenarios, some with no
  test link
- When: the agent calls `find_scenarios` with `status: "proposed"` and
  `untested: true`
- Then: the proposed scenarios that cite no test are listed, grouped by
  feature
- and the other filters are `folder`, `flag`, `attribute`, `negative` and
  `assigned`, and every filter given must hold
- and a call with no filter is refused, naming the filters

[test: find_scenarios lists the proposed scenarios with no test, by feature : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L684 ]
[test: every filter given must hold, and a call with none is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L696 ]

## S14: Where a new behaviour belongs @v1 [proposed]

- Given: a piece of behaviour the agent is about to specify
- When: the agent calls `suggest_feature` with its text
- Then: up to five features are listed, the best first, each with the
  scenarios and the shared tests, tickets or flags that put it there
- and a scenario that already says the same thing is named as such, so the
  agent adds a version instead of a duplicate
- and when nothing is close the answer says so and lists the folders, for
  a new feature

[test: suggest_feature ranks the features a behaviour is closest to : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L712 ]
[test: a scenario that already says the same thing is named as such : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L720 ]
[test: when nothing is close the folders a new feature could go in are listed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L727 ]

## S15: Propose a scenario @v1 [proposed]

- Given: a feature with two scenarios
- When: the agent calls `propose_scenario` with the feature, a name and a
  body
- Then: the feature file gains `## S3: <name> @v1 [proposed]` after the
  others, with the body under it, and the file is in the app's canonical
  form
- and the call may carry a ticket, flags, attributes, `negative`, and
  `after`, the scenario the new one follows
- and the app takes the change in as it takes any edit made on disk, and
  commits and pushes it on its next sync
- and the answer is the scenario as S4 names it
- and a name that is already proposed in the feature is reworded in place,
  and the answer says so

[test: propose_scenario adds a proposed scenario at the end of the file in canonical form : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L740 ]
[test: a new scenario can follow another and carry a ticket, flags, attributes and the negative mark : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L755 ]
[test: a name already proposed is reworded in place and keeps its test links : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L790 ]
[test: a name or a body that would break the file is refused and nothing is written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L805 ]
[test: the write tools return the new text and touch no file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1222 ]

## S16: A published scenario gets a new version @v1 [proposed]

- Given: a scenario "Retry schedule" published as `@v1`
- When: the agent calls `propose_scenario` with that name
- Then: the file gains `Retry schedule @v2 [proposed]` right after `@v1`
- and `@v1` is not changed by a character

[test: a published scenario gets the next version and keeps every character : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L821 ]
[test: the next version goes right after the published one, not at the end : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L842 ]

## S17: Start a new feature @v1 [proposed]

- Given: a folder `billing` in the spec folder
- When: the agent calls `create_feature` with the folder, the name
  "Collect premium" and a description
- Then: `specs/billing/collect-premium.feature.md` exists with the name as
  its heading and the description under it
- and a folder that does not exist yet is created
- and a name whose file exists is refused, with that feature's link

[test: create_feature writes the file the name's slug gives, in a folder made on the way : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L857 ]
[test: a feature whose file exists is refused with its link, and so is a description with scenarios : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L876 ]

## S18: Link a test to a scenario @v1 [proposed]

- Given: a scenario with no test
- When: the agent calls `link_test` with the scenario, a test's name and
  its GitHub url with a line
- Then: the scenario's body ends with
  `[test: <name> : <url>#L<line> ]`
- and the same test linked again moves its line instead of adding a second
  link
- and a published scenario takes a test link as a proposed one does
- and a url with no line, a url that is not GitHub's, or a name with a `:`
  is refused, saying which (external-links/test-traceability.feature.md)

[test: link_test ends the scenario with the test's line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L894 ]
[test: the same test linked again moves its line instead of adding a second link : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L904 ]
[test: a published scenario takes a test link and its body stays : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L919 ]
[test: a url with no line, a url off GitHub and a name with a colon are refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L932 ]

## S19: Check a spec before saving it @v1 [proposed]

- Given: a feature file an agent wrote by hand, with a heading
  `## Retry schedule [proposed]` that has no version
- When: the agent calls `validate_spec` with the file's path or its text
- Then: the answer lists each problem with its line: a heading that reads
  as a scenario but will not parse, and why; a code fence left open; two
  scenarios with one name and version; a status other than `[proposed]`
  that the file did not have before; a published body that differs from
  the committed one
- and a file with none answers so, with the number of scenarios it read
- and nothing is written

[test: validate_spec lists each problem with its line and writes nothing : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L969 ]
[test: a published body that differs from the committed one is a problem : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L988 ]
[test: a clean file answers with the number of scenarios it read, and notes what will not stay : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1021 ]
[test: a text is checked against the one before it, and the answer is the same list as text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1255 ]

## S20: No tool publishes or deletes @v1 [proposed]

- Given: a session with the specs server
- Then: no tool publishes, unpublishes, deletes, moves or renames a
  scenario, a feature or a folder
- and every scenario a tool writes is `[proposed]`: a call that asks for
  another status is refused

[test: no tool publishes, deletes, moves or renames : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1036 ]
[test: a call that asks for another status is refused : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1046 ]

## S21: A read-only spec folder refuses the write tools @v1 [proposed]

- Given: a spec folder the user cannot push to, or the read-only app
- When: the agent calls `propose_scenario`, `create_feature` or
  `link_test`
- Then: the call is refused, saying the folder is read-only, and no file
  changes
- and the other tools answer as in any folder
- and whether the folder is read-only is settled when the session starts:
  the app tells the server as it starts it

[test: a read-only folder refuses the three write tools and changes no file : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1064 ]
[test: a read-only folder answers the other tools as any folder does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/mcpSpecs.test.ts#L1076 ]
[test: a spec folder the user cannot push to is said read-only to its specs server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L206 ]
[test: the read-only app says every spec folder read-only to its specs server : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L214 ]

## S22: The specs server is switched on in Settings @v1 [proposed]

- Given: a fresh install, where the specs server is off
- When: the user opens Settings → Workflow
- Then: a switch "Specs MCP server for agent sessions" says the server is
  off, and agent sessions get no `specdriven-specs` server
- When: the user turns the switch on
- Then: each coding agent session started after that in a spec folder gets
  the server (S1), and the setting is kept in the app's settings file
- and a session already running keeps the servers it started with: turning
  the switch on or off changes only the sessions started after
- and the switch is off when absent from the settings file
- and the demo and the hosted app show no switch and refuse to turn it on

[test: the specs server is off until it is switched on in Settings : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L221 ]
[test: the specs MCP server is switched on and off in Settings, for the sessions started after : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1168 ]
[test: the demo and the hosted app cannot switch the specs MCP server on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentEngine.test.ts#L1200 ]
[test: the specs server setting is off unless explicitly true : https://github.com/SpecDriven/specdriven-app/blob/main/tests/agentMcp.test.ts#L236 ]
