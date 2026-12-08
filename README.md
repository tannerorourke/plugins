# tannerorourke plugins

Curated set of plugins designed and developed by Tanner O'Rourke. All our supported on the Claude Code plugin marketplace, working on extending functionality to Codex and beyond.

## Plugins

| Name | What it does | Repository |
| --- | --- | --- |
| `pnw-outdoor-planner` | Researches a Pacific Northwest outdoor trip across six factor agents and returns a sourced go/no-go verdict. Weather and avalanche risk skills are available on their own. | [tannerorourke/pnw-outdoor-planner](https://github.com/tannerorourke/pnw-outdoor-planner) |
| `shopping-research` | A suite of tools and skills for finding the best product price. Product search, cross-retailer prices, Amazon price history, and community deals over free sources, with self-reported coverage on every call. Runs a local MCP server in order to utilize a Chromium window to get CamelCamelCamel price history (requires `uv`). The plugin carries the server and the skill for Claude Code; the Claude Desktop app takes the server from the repository's `.mcpb` bundle. | [tannerorourke/shopping-research-mcp](https://github.com/tannerorourke/shopping-research-mcp) |
| `executor` | Runs a written plan as contracted checkpoints. Each one is briefed to a delegate agent, gated by its own acceptance commands, and recorded in a trace when the run closes. Brings five skills, five agents, and the hooks that run the gate. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/executor) |
| `roster` | Practice packs a session or a delegate reads before it works: the experience rules every project passes, a design procedure with rules for five media, and four review lenses, routed by one skill. Installs alone, and names the `executor` agents where they help. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/roster) |
| `scribe` | 'esquire' Writing standards and workflows for code, prose, and visual content: code style and comments budget, draw.io diagram generator, and a voice skill instructing speaking/writing in many different tones (runs better *with* provided writing samples). | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/scribe) |
| `counsel` | Tools guiding how to think. Brainstorming into plans, get an unbiased second opinion, and run simple and deep agent research. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/counsel) |
| `smith` | 'smithy' Authoring, repairing, and knowledge on applied tooling: skills, agents, agent systems, plugins, MCP, and RAG (core data structures, process). A research job kicks off on the 1st of each month to pull up-to-date docs from relevant API's (Claude Code, OpenAI) and sync information. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/smith) |
| `operator` | 'odd-job'. Launch a local command under a memory cap with an exit line, watches a job until it ends, and reaches, sets up and tears down a rented node over ssh. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/operator) |

## Installation

Add the marketplace once, then install any plugin from it:

```bash
claude plugin marketplace add tannerorourke/plugins
claude plugin install pnw-outdoor-planner@tannerorourke
claude plugin install shopping-research@tannerorourke
claude plugin install executor@tannerorourke
claude plugin install roster@tannerorourke
claude plugin install scribe@tannerorourke
claude plugin install counsel@tannerorourke
claude plugin install smith@tannerorourke
claude plugin install operator@tannerorourke
```

Pull new entries and versions, then validate with:

```bash
claude plugin marketplace update tannerorourke  # pull new entries
claude plugin validate .                        # validate plugins
```

> **Note on availability:** On Claude Desktop, plugins with local MCP servers take their tools from the `.mcpb` bundle in the plugin's repository, with keys entered under Settings $\rightarrow$ Extensions. Their skills still come from this marketplace; without one, the bundle's server carries only its essential instructions.
>
> On claude.ai, find the plugins tab in the lefrt sidebar (it changes) $\rightarrow$ Add $\rightarrow$ Add marketplace $\rightarrow$ enter `tannerorourke/plugins`. Skills load in chat in a browser or on a phone, with no local tools to call. Agents, hooks, and local MCP servers run only in Claude Code and Cowork.

## License

Each listed plugin carries its own MIT license.
