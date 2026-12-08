# tannerorourke plugins

Curated set of plugins designed and developed by Tanner O'Rourke. All are supported on the Claude Code plugin marketplace, working on extending functionality to Codex and beyond.

## Plugins

| Name | What it does | Repository |
| --- | --- | --- |
| `pnw-outdoor-planner` | Researches a Pacific Northwest outdoor trip across six factor agents and returns a sourced go/no-go verdict. Weather and avalanche risk skills are available on their own. | [tannerorourke/pnw-outdoor-planner](https://github.com/tannerorourke/pnw-outdoor-planner) |
| `shopping-research` | A suite of tools and skills for finding the best product price. Product search, cross-retailer prices, Amazon price history, and community deals over free sources, with self-reported coverage on every call. Runs a local MCP server in order to utilize a Chromium window to get CamelCamelCamel price history (requires `uv`). The plugin carries the server and the skill for Claude Code; the Claude Desktop app takes the server from the repository's `.mcpb` bundle. | [tannerorourke/shopping-research-mcp](https://github.com/tannerorourke/shopping-research-mcp) |
| `executor` | Runs a written plan as contracted checkpoints. Each one is briefed to a delegate agent, gated by its own acceptance commands, and recorded in a trace when the run closes. Brings five skills, five agents, and the hooks that run the gate. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/executor) |
| `guild` | Practice packs a session or a delegate reads before it works: the experience rules every project passes, a design procedure with rules for five media, and four review lenses, routed by one skill. Installs alone, and names the `executor` agents where they help. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/guild) |
| `squire` | Writing standards for code, prose, and diagrams: a code style with a comment budget, a draw.io diagram contract, and a voice skill that writes in a tone picked by reader and purpose (it writes better *with* your own writing samples). Two hooks check Python comments and markdown prose on every write. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/squire) |
| `counsel` | Tools for thinking before building: brainstorm an idea into a plan, get an adversarial second opinion on a decision, and run research from a quick scout to a parallel panel of agents, with cited reports. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/counsel) |
| `smithy` | Authoring Claude's own tools: write, validate and repair skills, and reason an agent or multi-agent design through to an approved brief. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/smithy) |
| `odd-job` | Work that outlives a turn: launch a local command under a memory cap with an exit line, watch a job until it ends, and reach, set up and tear down a rented node over ssh. Built with ML workloads in mind. | [tannerorourke/toolkit](https://github.com/tannerorourke/toolkit/tree/main/plugins/odd-job) |

## Installation

Add the marketplace once, then install any plugin from it:

```bash
claude plugin marketplace add tannerorourke/plugins
claude plugin install pnw-outdoor-planner@tannerorourke
claude plugin install shopping-research@tannerorourke
claude plugin install executor@tannerorourke
claude plugin install guild@tannerorourke
claude plugin install squire@tannerorourke
claude plugin install counsel@tannerorourke
claude plugin install smithy@tannerorourke
claude plugin install odd-job@tannerorourke
```

Pull new entries and versions, then validate with:

```bash
claude plugin marketplace update tannerorourke  # pull new entries
claude plugin validate .                        # validate plugins
```

> **Note on availability:** On Claude Desktop, plugins with local MCP servers take their tools from the `.mcpb` bundle in the plugin's repository, with keys entered under Settings $\rightarrow$ Extensions. Their skills still come from this marketplace; without one, the bundle's server carries only its essential instructions.
>
> On claude.ai, find the plugins tab in the left sidebar (it changes) $\rightarrow$ Add $\rightarrow$ Add marketplace $\rightarrow$ enter `tannerorourke/plugins`. Skills load in chat in a browser or on a phone, with no local tools to call. Agents, hooks, and local MCP servers run only in Claude Code and Cowork.

## License

Each listed plugin carries its own MIT license.
