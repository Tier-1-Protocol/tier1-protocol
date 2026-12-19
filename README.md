# Tier 1 Protocol™

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-app.tier1protocol.mcp-blue)](https://registry.modelcontextprotocol.io/v0/servers/app.tier1protocol.mcp%2Ftier-1-protocol/versions/latest)
[![Glama](https://img.shields.io/badge/Glama-Healthy_100%25-green)](https://glama.ai/mcp/connectors/app.tier1protocol.mcp/tier-1-protocol)
[![Tools](https://img.shields.io/badge/MCP_tools-11-orange)](https://platform.tier1protocol.app/connect/)
[![License](https://img.shields.io/badge/docs-CC_BY_4.0-lightgrey)](LICENSE)
[![Website](https://img.shields.io/badge/tier1protocol.network-live-black)](https://www.tier1protocol.network)

**The world's first encrypted semantic filesystem.** A search company, not a
security company: Tier 1 finds the quotation that matters in your corpus and
reads outward from it — so your AI agent stops re-reading everything and
starts citing exactly what it needs. Saves AI usage on every session.

## Pricing

| Lane | Price | Start |
|---|---|---|
| Hosted MCP | $19/month | [3-day free trial, no card](https://platform.tier1protocol.app/pricing/) |
| Tier 1 Local 1.3.0 | $29/month or $249/year | [Linux x86_64, post-quantum](https://www.tier1protocol.network/local/) |
| Free demo | $0 | [Try it](https://platform.tier1protocol.app/free/) |

Entitlement gates service, never data: a lapsed subscription never locks
decryption or reading of your own corpus.

## Connect in one minute

1. **Create your account first.** [Start the 3-day free trial, no card](https://platform.tier1protocol.app/pricing/)
   ($19/month after), or sign in — sign-in is your account email, no password.
2. **Add Tier 1 to any MCP client** that supports remote HTTP servers with
   OAuth 2.1. MCP endpoint: `https://mcp.tier1protocol.app/mcp`
   (anonymous discovery open, 11 tools). The examples below are the same
   endpoint in each client's own config syntax — use whichever client you
   already run.

**Cursor** (and other clients using the `mcpServers` shape):

```json
{ "mcpServers": { "tier1": { "url": "https://mcp.tier1protocol.app/mcp" } } }
```

**VS Code** (`.vscode/mcp.json` — note `servers` and `"type": "http"`):

```json
{ "servers": { "tier1": { "type": "http", "url": "https://mcp.tier1protocol.app/mcp" } } }
```

**Windsurf** (note `serverUrl`, not `url`):

```json
{ "mcpServers": { "tier1": { "serverUrl": "https://mcp.tier1protocol.app/mcp" } } }
```

**Claude / ChatGPT:** add a custom connector with the endpoint above and
sign in with your account email. ChatGPT custom connectors require
developer mode — enable it first, or use another MCP client above.

**Claude Code:** `claude mcp add --transport http tier1 https://mcp.tier1protocol.app/mcp`

Full steps: https://platform.tier1protocol.app/connect/

## What you get

- `search` with batch `queries[]` — parallel questions, quotation + receipt
  per hit, expansion on demand instead of context stuffing.
- Continuity tools: write/append/update/read documents your agent keeps.
- Index your own sources; free lane capped, paid-only tools answer 402 with
  the trial path — never a dead end.
- Local: ML-KEM-1024 + ML-DSA-87 (CNSA 2.0 post-quantum), encrypted at rest.

## Docs & examples

- [Examples](examples/) — first search, batch queries, continuity notes.
- [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Support](SUPPORT.md)

## License

Documentation and examples in this repository: CC BY 4.0 (see LICENSE).
The Tier 1 Protocol product is commercial software; see pricing above.
This repo is the public docs/examples surface — product source is not
published here, and no source, patent, or trademark rights are granted.
See NOTICE.md.
