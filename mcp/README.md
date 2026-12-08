# Qotify public MCP server (read-only)

Endpoint: `https://qotify.io/api/public/mcp`. Transport: streamable HTTP. Authentication: none.

The server is read-only. It places no orders, changes no agents and moves no money.

## Tools

| Tool | What it returns |
|---|---|
| `list_markets` | Stocks, ETFs and crypto pairs a Qotify agent can trade, with the data source and its delay. Pass `symbol` to check one symbol. |
| `list_strategy_templates` | The starting ideas, exact rules and ready-made agent that Qotify setup offers. Every agent starts in simulation. |
| `get_offers` | Qotify plans and current US prices. Other countries may see a local price at checkout. |
| `create_trial_link` | A sign-up link whose setup chat opens with your strategy typed in. It creates nothing. |

The same data is available as a REST API: `https://qotify.io/api/public/v1`. OpenAPI spec: `https://qotify.io/openapi.json`.

## Connect it

Claude Code:

```sh
claude mcp add --transport http qotify https://qotify.io/api/public/mcp
```

Claude Desktop and claude.ai: Settings, Connectors, Add custom connector, then paste the endpoint.

Cursor (`~/.cursor/mcp.json`) and other clients that accept a URL: see [`cursor.json`](cursor.json).

VS Code (`.vscode/mcp.json`): see [`vscode.json`](vscode.json).

Clients that only start local servers: see [`stdio-bridge.json`](stdio-bridge.json). It uses `mcp-remote`.

## Try it

Ask your assistant: "Which crypto pairs can a Qotify agent trade?" or "Make me a Qotify trial link for a weekly DCA on SPY."

## Risk

Agents in Qotify (qotify.io) start on paper with simulated money. Live trading is off by default. Real money can be lost, including everything put in. Paper results do not predict live results. Not investment advice. Qotify is not a broker and never holds funds.
