# apiserpent-mcp

MCP server that wires [Serpent API](https://apiserpent.com) web search into MCP clients. It exposes a single `search` tool over stdio so agents in Claude, Cursor, Grok, and similar hosts can use live SERP data instead of a built-in web search.

The server calls the Deep Search endpoint `GET https://apiserpent.com/api/search`. One request can return organic results plus related searches, ads, People Also Ask, featured snippets, and other SERP blocks.

Current version: **1.0.0**

## Features

- Single MCP tool `search`, stdio transport
- Engines: Google, Bing, Yahoo, DuckDuckGo, Brave
- Result counts: `30` / `50` / `100` (default `50`)
- Localized results via country code (default `us`)
- API key passed as a CLI argument and sent as `X-API-Key`

## Requirements

- [Go](https://go.dev/dl/) **1.25.4** or later
- A [Serpent API](https://apiserpent.com) key (new accounts get 10 shared free calls; sign in at the [dashboard](https://apiserpent.com/login))

## Build

```bash
git clone <repo-url>
cd apiserpent-mcp
go build -o apiserpent-mcp .
```

Cross-compile examples:

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 go build -o apiserpent-mcp-linux-amd64 .

# macOS Apple Silicon
GOOS=darwin GOARCH=arm64 go build -o apiserpent-mcp-darwin-arm64 .

# Windows amd64
GOOS=windows GOARCH=amd64 go build -o apiserpent-mcp.exe .
```

Run from source without a binary:

```bash
go run . <api-key>
```

## Run

```bash
./apiserpent-mcp <api-key>
```

If the API key is missing, the process exits with:

```text
usage: apiserpent-mcp <api-key>
```

The server speaks **stdio**. Start it as a subprocess of an MCP client, not as an interactive terminal program. Logs go to stderr so they do not mix with the MCP protocol.

## MCP client setup

Replace `command` with the absolute path to your binary and `YOUR_API_KEY` with a real key.

### Claude Desktop / Cursor / generic mcp.json

```json
{
  "mcpServers": {
    "apiserpent": {
      "command": "/absolute/path/to/apiserpent-mcp",
      "args": ["YOUR_API_KEY"]
    }
  }
}
```

Claude Desktop config paths:

| OS | Path |
|------|------|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

Cursor: `Settings → MCP`, or a project `.cursor/mcp.json`.

### Development with `go run`

```json
{
  "mcpServers": {
    "apiserpent": {
      "command": "go",
      "args": ["run", ".", "YOUR_API_KEY"],
      "cwd": "/absolute/path/to/apiserpent-mcp"
    }
  }
}
```

## Tool: `search`

Performs a web search. Query length is capped at 2,048 characters.

| Parameter | Type | Required | Description |
|------|------|------|------|
| `query` | string | yes | Search query, max 2,048 characters |
| `num` | integer | no | Result count: `30`, `50`, or `100`. Default `50` |
| `engine` | string | no | `google`, `bing`, `yahoo`, `ddg`, or `brave`. Default `google` |
| `country` | string | no | Country code (e.g. `us`, `de`, `cn`). Default `us` |

The server always sends `safe=off` and `include_aio=false`. HTTP timeout is 3 minutes.

Example call:

```json
{
  "query": "cheapest SERP API 2026",
  "num": 50,
  "engine": "google",
  "country": "us"
}
```

A successful response is pretty-printed JSON text. HTTP status ≥ 400 is returned as a tool error, including the status code and body.

## Layout

```text
apiserpent-mcp/
├── go.mod
├── go.sum
├── main.go
└── README.md
```

Depends on [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) v1.7.0.

## Links

- [Serpent API](https://apiserpent.com)
- [API docs](https://apiserpent.com/docs)
- [MCP protocol](https://modelcontextprotocol.io)
