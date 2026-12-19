# kids.co.uk MCP Server

Find days out, free things to do, classes, holiday camps and kids' parties in 24 UK cities, with prices, ages and links to [kids.co.uk](https://kids.co.uk/) guides.

This is a hosted, read-only Model Context Protocol (MCP) server provided by [kids.co.uk](https://kids.co.uk/). It requires no API key, no account and no local installation.

## Remote Endpoint

- **Streamable HTTP URL:** `https://kids.co.uk/mcp`
- **Authentication:** None (public, read-only)
- **Protocol:** MCP over Streamable HTTP (JSON-RPC 2.0 via `POST`)
- **Website:** [https://kids.co.uk/](https://kids.co.uk/)

## Coverage

- **24 UK cities:** Birmingham, Bradford, Brighton, Bristol, Cambridge, Cardiff, Coventry, Edinburgh, Exeter, Glasgow, Leeds, Leicester, Liverpool, London, Manchester, Newcastle, Norwich, Nottingham, Oxford, Plymouth, Sheffield, Southampton, Surrey and York.
- **8 categories:** `activities`, `classes`, `clubs`, `days-out`, `free-things-to-do`, `holiday-camps`, `kids-parties` and `tutors`.
- **974 local activity listings** and **9 practical UK parent guides**.

## Tools

All four tools are read-only (`readOnlyHint: true`) and return canonical `kids.co.uk` URLs:

1. **`list_cities`** (List UK Cities)
   - Inputs: none
   - Returns all 24 UK cities with slug, canonical `https://kids.co.uk/{city}/` URL and available categories.
2. **`search_activities`** (Search UK Kids Activities)
   - Inputs: `query` (optional text), `city` (optional slug or name), `category` (optional category slug), `free_only` (optional boolean), `limit` (optional integer, default 10, max 25).
   - Returns matching venues and providers with area, ages/best-for, cost, summary, canonical `kids.co.uk` page URL and official site link where available.
3. **`get_city_guide`** (Get UK City Family Guide)
   - Inputs: `city` (required slug or name), `category` (optional category slug).
   - Returns the city introduction, canonical city URL and listings grouped by category.
4. **`list_guides`** (List UK Parenting & Activities Guides)
   - Inputs: `topic` (optional keyword filter).
   - Returns the 9 UK parent guides under `https://kids.co.uk/guides/` with titles, summaries and canonical URLs.

## Client Configuration

Add the remote Streamable HTTP server to any MCP client that supports remote HTTP servers:

```json
{
  "mcpServers": {
    "kids-co-uk": {
      "url": "https://kids.co.uk/mcp"
    }
  }
}
```

## Quick Test with `curl`

List available tools:

```bash
curl -s https://kids.co.uk/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Search free museums in London:

```bash
curl -s https://kids.co.uk/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_activities","arguments":{"city":"london","free_only":true,"query":"museum","limit":3}}}'
```

## License

MIT. Directory data and guides are published by [kids.co.uk](https://kids.co.uk/).
