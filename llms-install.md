# Installing the Optiway MCP server (for AI agents)

Optiway is a hosted remote MCP server. There is nothing to clone, build or install, and no API key is needed.

- URL: `https://mcp.optiway.io/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

Add this to `cline_mcp_settings.json` (Cline → MCP Servers → Configure):

```json
{
  "mcpServers": {
    "optiway": {
      "type": "streamableHttp",
      "url": "https://mcp.optiway.io/mcp",
      "disabled": false
    }
  }
}
```

## Other clients

- Cursor: `~/.cursor/mcp.json` → `{"mcpServers": {"optiway": {"url": "https://mcp.optiway.io/mcp"}}}`
- VS Code: `.vscode/mcp.json` → `{"servers": {"optiway": {"type": "http", "url": "https://mcp.optiway.io/mcp"}}}`
- Claude Code: `claude mcp add --transport http optiway https://mcp.optiway.io/mcp`

## Check that it works

After connecting, the server lists four tools: `plan_route`, `edit_route`, `import_stops`, `estimate_delivery_price`. A quick test prompt:

> Use Optiway to plan a route from 350 5th Ave, New York, leaving at 8:00 and coming back there. Stops: 1 Times Sq, 11 Wall St, 1000 5th Ave. Miles.

It should return the stops in order with arrival times, the total distance and a driver link.
