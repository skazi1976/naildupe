# Installing the NailDupe MCP server (instructions for AI agents)

NailDupe is a **hosted, remote MCP server**. There is nothing to download, build or run locally, and no API key, account or environment variable is needed.

- Transport: Streamable HTTP
- URL: `https://naildupe.com/mcp`
- Auth: none
- Tools: `search_nail_products`, `search_guides`, `get_guide` (all read-only)

## Steps

1. Open the user's MCP settings file for the current client (for Cline: `cline_mcp_settings.json`).
2. Add this entry inside `mcpServers` (keep any existing servers):

```json
"naildupe": {
  "type": "streamableHttp",
  "url": "https://naildupe.com/mcp",
  "disabled": false,
  "autoApprove": []
}
```

   Some clients use `"type": "http"` instead of `"streamableHttp"`: use whichever the client documents for remote HTTP servers.

3. Save the file. The client connects automatically; no local process needs restarting.
4. If the client cannot connect to remote HTTP servers, use the stdio bridge instead (requires Node.js 18+):

```json
"naildupe": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "https://naildupe.com/mcp"]
}
```

## Check it works

Call `search_nail_products` with `{"query": "cat eye gel polish", "country": "US", "max_results": 3}`. Each listing should come back with a price, a link and the label that cat eye gel needs a magnet.
