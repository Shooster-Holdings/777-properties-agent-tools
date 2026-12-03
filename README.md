# 777 Properties agent tools

Search Broward County commercial listings and read articles directly from 777 Properties. The Streamable HTTP MCP server at https://777properties.com/mcp offers public, read-only tools without credentials.

Install the property search and article research skills with:

```sh
npx skills add Shooster-Holdings/777-properties-agent-tools
```

Clients that support Agent Plugins can load the root plugin.json and mcp.json. With a general MCP client, add the public server URL and use list_taxonomy followed by search_listings to find current inventory. Call get_listing with a published slug for the source page, price and property details.

[Agent guidance](https://777properties.com/AGENTS.md) · [OpenAPI reference](https://777properties.com/openapi.json) · [Website](https://777properties.com)

The public MCP entry is active in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Shooster-Holdings%2F777-properties/versions/latest). The skills directory lists [Find commercial space](https://skills.sh/shooster-holdings/777-properties-agent-tools/find-commercial-space) and [Research property articles](https://skills.sh/shooster-holdings/777-properties-agent-tools/research-property-articles).
