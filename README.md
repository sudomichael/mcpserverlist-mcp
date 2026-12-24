# mcpserverlist-mcp

[![sudomichael/mcpserverlist-mcp MCP server](https://glama.ai/mcp/servers/sudomichael/mcpserverlist-mcp/badges/score.svg)](https://glama.ai/mcp/servers/sudomichael/mcpserverlist-mcp)
[![MCP directories](https://mcpserverlist.io/where-listed/sudomichael/mcpserverlist-mcp/badge.svg)](https://mcpserverlist.io/where-listed/sudomichael/mcpserverlist-mcp)

Stdio MCP server for [MCP Server List](https://mcpserverlist.io). It connects to the hosted service at `https://mcpserverlist.io/mcp` and passes tools through unchanged, so any stdio-only client or directory can use it.

## Publish your MCP server from your AI client

Add it, then say: **publish my MCP server everywhere: https://github.com/you/your-server**

| Tool | What it does |
| --- | --- |
| `check_server` | Free, answers in seconds. Where your server is listed, with links, and where it is missing. |
| `publish_server` | The exact list, the price ($49 once) and one approval link for you. |
| `publish_status` | Every directory with its state and listing link. |

No account or API key. Your agent cannot pay or approve for you: you open the link, sign in with GitHub to prove the repo is yours, and pay. Nothing is sent before that. Setup for Claude Code, Cursor and Codex: https://mcpserverlist.io/agents

## What MCP Server List does

It gets your MCP server listed in MCP directories. The check is free: it reads your public repository and shows which directories fit and what blocks the rest. The paid launch is $49 once per server: we send the submissions, write the web-form answers for the rest, and track every listing for 90 days.

- [Where is my MCP server listed?](https://mcpserverlist.io/where-listed): free live report for any public repository, with a README badge
- [List of MCP server directories](https://mcpserverlist.io/directories): every directory, how it takes submissions, what it requires
- [How to submit an MCP server to directories](https://mcpserverlist.io/guides/submit-mcp-server-to-directories): the step-by-step guide
- [Best MCP servers](https://mcpserverlist.io/best) and the [full MCP servers list](https://mcpserverlist.io/servers), with install commands for Claude Code, Cursor, VS Code and Codex
- [Pricing](https://mcpserverlist.io/pricing)

## Install

Run with `npx -y mcpserverlist-mcp` (Node 20 or newer).

**Claude Desktop** (`claude_desktop_config.json`), **Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "mcpserverlist": {
      "command": "npx",
      "args": ["-y", "mcpserverlist-mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add mcpserverlist -- npx -y mcpserverlist-mcp
```

To use an API key, add `"env": { "MCP_SERVER_LIST_API_KEY": "..." }` to the config above, or pass `-e MCP_SERVER_LIST_API_KEY=...` to `claude mcp add`.

### Direct remote (no install)

Clients that support Streamable HTTP can connect straight to the hosted server:

```sh
claude mcp add --transport http mcpserverlist https://mcpserverlist.io/mcp
```

Or in a JSON config, `{ "mcpServers": { "mcpserverlist": { "url": "https://mcpserverlist.io/mcp" } } }`.

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `MCP_SERVER_LIST_API_KEY` | No | Sent as `Authorization: Bearer <key>`. Only sent when set. Not needed to check or publish. |
| `MCP_SERVER_LIST_URL` | No | Remote endpoint. Default `https://mcpserverlist.io/mcp`. |

## API key

The three tools above need no key. Customers of the API can call the older, detailed tools by name with a key from `create_account`; `https://mcpserverlist.io/mcp?tools=all` lists them.

## Behavior

- Connects to the remote at startup. If that fails, it prints an error to stderr and exits non-zero. Stdout carries only MCP protocol traffic.
- Forwards `tools/list` and `tools/call` unchanged. Resources and prompts are forwarded only if the remote advertises them. The remote's server instructions are mirrored.
- If the connection to the remote drops, a request reconnects and retries once.

## Development

```sh
npm install
npm test   # builds, then runs tests against an in-process fake remote
```

## License

MIT
