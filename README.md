# mcpserverlist-mcp

[![sudomichael/mcpserverlist-mcp MCP server](https://glama.ai/mcp/servers/sudomichael/mcpserverlist-mcp/badges/score.svg)](https://glama.ai/mcp/servers/sudomichael/mcpserverlist-mcp)

Stdio MCP server for [MCP Server List](https://mcpserverlist.io). It connects to the hosted service at `https://mcpserverlist.io/mcp` and passes tools through unchanged, so any stdio-only client or directory can use it.

## What MCP Server List does

It gets your MCP server listed in MCP directories. The check is free: it reads your public repository and shows which directories fit and what blocks the rest. The paid launch is $49 once per server: we send the submissions, write the web-form answers for the rest, and track every listing for 90 days.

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
| `MCP_SERVER_LIST_API_KEY` | No | Sent as `Authorization: Bearer <key>`. Only sent when set. |
| `MCP_SERVER_LIST_URL` | No | Remote endpoint. Default `https://mcpserverlist.io/mcp`. |

## Anonymous vs. API key

Discovery and check tools work without a key. Tools that act on your account (your servers, submissions) need an API key, which you get by calling the `create_account` tool. Use `tools/list` for the current set.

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
