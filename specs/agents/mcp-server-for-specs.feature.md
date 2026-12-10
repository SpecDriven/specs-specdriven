# MCP server for Specs

**Created by:** David Vydra

**Updated by:** David Vydra

An AI agent that works through MCP tools should reach the specifications
without opening files: find the behaviour a task touches, read a feature,
see which test pins a scenario, and write a new scenario the app reads as
intended. The app hands every coding session an MCP server over the spec
folder the session was started in.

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
| Scenario | its versions, tests, ticket, pull requests, flags and attributes |
| Test | every scenario that cites it, and its file |
| Ticket, pull request | every feature and scenario that names it |
| Feature flag, custom attribute | every feature and scenario that carries it |

The graph does not understand a paraphrase: "declined card" finds
"payment failure" only when a word or a node connects them. The caller is
a language model and rephrases; the server never guesses.

## The tools

| Tool | What it answers |
| --- | --- |
| `search_specs` | The scenarios and features matching a text, and what is connected to them |
| `related` | Everything connected to a scenario, test, ticket, pull request, flag or attribute |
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
- Roadmap and task pages, test cases and their latest results, event
  models, and the code's entities as nodes of the graph.
- Concept nodes an agent names for each scenario, to connect paraphrases.

## S1: An agent session gets the specs server @v1 [proposed]

- Given: a spec folder is open in the app
- When: a coding agent session starts in the agent pane
- Then: the app hands the session an MCP server of its own,
  `specdriven-specs`, beside any other server it hands out
- and the server reads the spec folder the session was started for, and no
  other folder
- and a session with no spec folder, a code repository opened on its own,
  gets no such server; the demo and the hosted app hand out none
- and the agent's own permission rules cover the tools as they cover any
  other: in a mode that asks, the first call raises the pane's permission
  card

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

## S3: The answers follow the files @v1 [proposed]

- Given: a session with the specs server
- When: a feature file changes on disk — saved by the app, pulled from a
  teammate, or written by the agent itself
- Then: the next call answers from the changed file
- and the graph and the search index are rebuilt only when the files'
  fingerprint changes: a call over an unchanged folder reads no file again
- and a draft, which is in no file, is in no answer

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

## S5: The server tells the agent the rules of the folder @v1 [proposed]

- Given: a session connecting to the specs server
- Then: the server's instructions say what each tool is for, that a
  scenario is cited by its link, and that publishing is a person's act in
  the app
- and the folder's `AGENTS.md`, its custom attribute keys and its members'
  names are one resource, `specdriven://conventions`, which the
  instructions tell an agent to read before it writes
- and a folder with no `AGENTS.md` yet gets the app's template there
  (agents/agents-md.feature.md)

## S6: The spec folder is read as one graph @v1 [proposed]

- Given: a spec folder whose scenarios carry tests, tickets, pull
  requests, feature flags and custom attributes
- When: the server builds its graph
- Then: there is a node for each folder, feature, scenario, scenario
  version, test, test file, ticket, pull request, feature flag, custom
  attribute value and member
- and an edge for each fact a file states: a folder contains a feature, a
  feature contains a scenario, a version is a version of a scenario, a
  scenario is tested by a test, a test is in a file, a feature or scenario
  is tracked by a ticket, implemented by a pull request, gated by a flag,
  tagged with an attribute, and a feature is assigned to a member
- and a link in a description or a body to another feature or scenario is
  an edge between the two
- and a test, a ticket, a pull request or a flag is one node however many
  scenarios name it: that is what connects scenarios that share no word
- and the graph is held in memory: the spec folder gets no new file and
  nothing is sent anywhere to build it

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

## S8: Everything connected to a test, a ticket or a scenario @v1 [proposed]

- Given: a test `tests/collect.test.ts` that three scenarios in two
  features cite
- When: the agent calls `related` with that file's path, a test's name, or
  a test's url
- Then: the three scenarios are listed, each with its feature and the test
  that connects it
- and the same call takes a ticket's key or url, a pull request's url, a
  flag's name, an attribute, or a feature's or scenario's link, and lists
  what is one edge away, grouped by kind
- and `kinds` keeps only the kinds asked for, and `depth: 2` adds what is
  two edges away, each with the path that reaches it
- and a name that is no node answers so, with the nearest names that are

## S9: List the features @v1 [proposed]

- Given: a spec folder with features in folders of several depths
- When: the agent calls `list_features`
- Then: the answer is the folder tree in the app's own order, each folder
  with its description, each feature with its name, its link and how many
  of its scenarios are published and how many proposed
- and `folder` answers with that folder's part of the tree only
- and a folder with no feature in it is listed, empty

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

## S11: Read one scenario and its versions @v1 [proposed]

- Given: the same feature
- When: the agent calls `get_scenario` with the feature and `S3`, or the
  scenario's name
- Then: the answer is every version of the scenario, newest first, each
  with its status, its body and its tests, and which one is published
- and its ticket, pull requests, flags, attributes and whether it is
  negative
- and `version: 1` answers with that version only
- and an image in a body is named by its link, not handed over

## S12: Find the tests that pin behaviour @v1 [proposed]

- Given: scenarios that cite tests in several files
- When: the agent calls `find_tests` with words of a test's name, a file
  path, or a scenario
- Then: each test is listed once with its name, its url with the line, and
  the scenarios that cite it
- and a scenario with no test answers that it has none
- and only tests a scenario cites are known: the server reads no code
  repository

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

## S14: Where a new behaviour belongs @v1 [proposed]

- Given: a piece of behaviour the agent is about to specify
- When: the agent calls `suggest_feature` with its text
- Then: up to five features are listed, the best first, each with the
  scenarios and the shared tests, tickets or flags that put it there
- and a scenario that already says the same thing is named as such, so the
  agent adds a version instead of a duplicate
- and when nothing is close the answer says so and lists the folders, for
  a new feature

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

## S16: A published scenario gets a new version @v1 [proposed]

- Given: a scenario "Retry schedule" published as `@v1`
- When: the agent calls `propose_scenario` with that name
- Then: the file gains `Retry schedule @v2 [proposed]` right after `@v1`
- and `@v1` is not changed by a character

## S17: Start a new feature @v1 [proposed]

- Given: a folder `billing` in the spec folder
- When: the agent calls `create_feature` with the folder, the name
  "Collect premium" and a description
- Then: `specs/billing/collect-premium.feature.md` exists with the name as
  its heading and the description under it
- and a folder that does not exist yet is created
- and a name whose file exists is refused, with that feature's link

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

## S20: No tool publishes or deletes @v1 [proposed]

- Given: a session with the specs server
- Then: no tool publishes, unpublishes, deletes, moves or renames a
  scenario, a feature or a folder
- and every scenario a tool writes is `[proposed]`: a call that asks for
  another status is refused

## S21: A read-only spec folder refuses the write tools @v1 [proposed]

- Given: a spec folder the user cannot push to, or the read-only app
- When: the agent calls `propose_scenario`, `create_feature` or
  `link_test`
- Then: the call is refused, saying the folder is read-only, and no file
  changes
- and the other tools answer as in any folder
