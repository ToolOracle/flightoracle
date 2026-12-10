# ✈️ flightOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**Travel MCP Server** — 8 tools | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-8-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/flight/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "flightoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/flight/mcp/"]
    }
  }
}
```

## Tools (8)

| Tool | Description |
|------|-------------|
| `flight_search` | Search round-trip or one-way flights between airports. Returns best flights, pri |
| `cheapest_flights` | Find the cheapest flights across a full month. Returns price-sorted options with |
| `one_way_search` | Search one-way flights with all filters. |
| `multi_city` | Price a multi-city route with 2+ legs. Returns per-leg pricing and total cost ra |
| `price_calendar` | Weekly price calendar for a route. Find the cheapest week to fly. |
| `route_compare` | Compare flight prices by airline for a route. Shows cheapest per airline, stops, |
| `airport_hub` | Find airport IATA codes for a city. Returns nearby airports and common codes. |
| `health_check` | Server status, API connectivity, supported features. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

flightOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.



**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/flight/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
