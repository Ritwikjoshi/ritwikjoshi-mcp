# Installing Ritwik Joshi Personal MCP Server in Cline

## Option 1: Remote Streamable HTTP / SSE Server (Recommended — Zero Setup)
Add the following entry to your `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "ritwikjoshi-mcp": {
      "url": "https://api.ritwikjoshi.com/mcp",
      "disabled": false,
      "autoApprove": [
        "speaker.profile",
        "speaker.keynotes",
        "speaker.tedx_talks",
        "speaker.events",
        "blog.search",
        "info.faq",
        "info.ai_positions",
        "booking.info"
      ]
    }
  }
}
```

## Option 2: Local Stdio Node.js Server
1. Clone `https://github.com/Ritwikjoshi/ritwikjoshi-mcp.git` and run `npm install`.
2. Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "ritwikjoshi-mcp": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/ritwikjoshi-mcp/index.js"],
      "disabled": false
    }
  }
}
```
