# Installing the RepairBot MCP server (notes for AI agents such as Cline)

RepairBot is a **remote** MCP server. There is nothing to clone, build or install, and no key, account or environment variable is needed.

- Endpoint: `https://repairbot.org/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

**Cline command line (3.x):** run this one command, nothing else is needed:

```
cline mcp add repairbot https://repairbot.org/mcp --transport streamableHttp --yes
```

**Cline in VS Code or another editor:** add this entry to `cline_mcp_settings.json` (MCP Servers, Configure) and keep any existing servers:

```json
{
  "mcpServers": {
    "repairbot": {
      "type": "streamableHttp",
      "url": "https://repairbot.org/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`"type": "streamableHttp"` must be set; without it Cline falls back to the older SSE transport.

## Check that it works

The server has five read-only tools: `repair_help`, `manual_lookup`, `repair_nearby`, `recall_search`, `energy_label`.
Call `repair_help` with `brand` "LG", `error_code` "OE", `appliance` "washer": the answer says that the washer is not draining, or draining too slowly.

Fair use: 20 lookups a minute and 200 a day per client.
