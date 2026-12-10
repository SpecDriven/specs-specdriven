# MCP server for specs

Create MCP server for AI agents that prefer MCP over reading specs from a file.

What tools should it have?

- semantic search
- test search
- Feature from a spec vector
- List of specs for a feature

## Where it is specified

The tools are specified in [MCP server for Specs](/features/agents/mcp-server-for-specs): twelve tools over a knowledge graph of the spec folder. The four above are there as `search_specs`, `find_tests`, `suggest_feature` and `get_feature`.

## Not yet

- The scenarios added or given a new version since a commit or a date.
- A check of a code branch for behaviour no scenario describes, for agents that run no hooks.
- Images a scenario shows, handed over as images.
- Pull requests as nodes of the graph: the app keeps a scenario's pull requests in its own document, not in the feature file the server reads.
- Roadmap and task pages, test cases and their latest results, event models, and the code's entities as nodes of the graph.
- Concept nodes an agent names for each scenario, to connect paraphrases.

## Limits of a graph as the basis of search

- It does not match a paraphrase: "declined card" finds "payment failure" only when a word or a node connects them. The calling agent rephrases and retries. Concept nodes or embeddings are the later fix if this hurts.
- The graph is only as rich as the project's links. A project with few test links, tickets and flags gets little more than keyword search.
