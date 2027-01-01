# EspeleoWorld MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-planadecu-espeleoworld-plugins-2a512904/badge.svg)](https://www.tensorblock.co/mcp/servers/github-planadecu-espeleoworld-plugins-2a512904)

Search the [EspeleoWorld catalogue](https://espeleoworld.com/) for European caves and shafts. Compare recorded depths and lengths, browse photographs and topographic surveys, and trace the history of exploration.

## Connect

Add **https://espeleoworld.com/mcp** as a remote Streamable HTTP server in your MCP client. The catalogue is free and read-only. No account, API key or local server is required. This repository contains the client configuration and a cave search skill. The hosted service runs separately.

For clients using JSON configuration:

```json
{
  "mcpServers": {
    "espeleoworld": {
      "type": "http",
      "url": "https://espeleoworld.com/mcp"
    }
  }
}
```

For Gemini CLI, run `gemini extensions install https://github.com/planadecu/espeleoworld-plugins`. For Claude Code, clone this repository and run `claude --plugin-dir ./espeleoworld-plugins` from its parent directory. Choose one connection method per client.

## Try it

- Which three caves are deepest in Catalonia?
- Show me photos and surveys of Cova Cuberes.
- Find caves in the Garraf massif with photographs and at least 100 metres of vertical development.

## Tools

| Tool | Purpose |
| --- | --- |
| places_search | Resolve place names to catalogue areas. |
| caves_search | Filter by name, location, measurements, media or features. |
| caves_rank | Rank catalogue records by length or depth within a region. |
| caves_get | Retrieve a cave by slug, including available surveys, photographs and history. |

Measurements describe catalogue records. Some represent a whole system shared by multiple entrances. Geographic searches may use approximate boundaries. Records cannot establish current access, permits, water conditions or safety.

The server receives the search terms and location filters your client sends. Avoid sensitive information. Photographs and surveys retain their original attribution and rights.

[About and contact](https://espeleoworld.com/en/about) · [Privacy](https://espeleoworld.com/en/privacy) · [Terms](https://espeleoworld.com/en/legal) · [Server manifest](https://espeleoworld.com/server.json)

For technical issues, open a GitHub issue without credentials or personal data.
