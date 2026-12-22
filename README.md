# Tier 1 Protocol™

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-app.tier1protocol.mcp-blue)](https://registry.modelcontextprotocol.io/v0/servers/app.tier1protocol.mcp%2Ftier-1-protocol/versions/latest)
[![Glama](https://img.shields.io/badge/Glama-Healthy_100%25-green)](https://glama.ai/mcp/connectors/app.tier1protocol.mcp/tier-1-protocol)
[![M8ven Score](https://m8ven.ai/badge/mcp/tier-1-protocol-tier1-protocol-a33v6f?v=c4fcfc36242857cdbff19dfde37ce9b0)](https://m8ven.ai/mcp/tier-1-protocol-tier1-protocol-a33v6f?s=readme)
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
| Hosted MCP | Prepaid packs $10/$20/$50/$100, 100 T1 = $1, no subscription, no trial | [Load a balance](https://platform.tier1protocol.app/pricing/) |
| Tier 1 Local 1.3.0 | $29/month or $249/year | [Linux x86_64, post-quantum](https://www.tier1protocol.network/local/) |
| Free demo | $0 | [Try it](https://platform.tier1protocol.app/free/) |

Entitlement gates service, never data: an empty balance never locks
decryption or reading of your own corpus. Unspent balance is refundable
within three days of purchase under the published early-exit formula:
the first $1 of remaining balance is kept and 80% of the rest is
refunded to the original payment method.

## Connect in one minute

1. **Create your account first.** [Load a prepaid balance](https://platform.tier1protocol.app/pricing/)
   ($10/$20/$50/$100 packs, 100 T1 = $1), or sign in — sign-in is your
   account email, no password.
2. **Add Tier 1 to any MCP client** that supports remote HTTP servers with
   OAuth 2.1. MCP endpoint: `https://mcp.tier1protocol.app/mcp`
   (anonymous discovery lists all 11 tools; a signed-in free-lane account
   lists its 8 — see the tool table below). The examples below are the same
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
  the load path — never a dead end.
- Local: ML-KEM-1024 + ML-DSA-87 (CNSA 2.0 post-quantum), encrypted at rest.

### The 11 tools, by lane

Hosted MCP has 11 tools. A signed-in account with no active plan rides the
free lane and lists 8 of them, capped; a positive prepaid balance
lists all 11. Directories that inspect as a free-lane account (Glama's
listing included) therefore show 8 — that is the free surface, not the
whole product.

| Tool | What it does | Lane |
|---|---|---|
| `search` | Parallel batch search; brief, exact excerpts, signed ids | Free, capped |
| `fetch` | Exact text behind one search result id | Free |
| `render_context_results` | Revalidate 1–6 result ids, show source coordinates | Free |
| `index_status` | Sources indexed, pending batches, index fingerprint | Free |
| `write_document` | Write a note into your library, versioned and indexed | Free, capped |
| `append_document` | Append to a document; new version auto-indexed | Free, capped |
| `update_document` | Replace a document's full text; new version auto-indexed | Free, capped |
| `read_document` | Read a document, current or prior version | Free |
| `authorize_sources` | Add user-selected private files to your context | Prepaid |
| `index` | Index one file's text into your library | Prepaid |
| `index_upload_token` | Mint a 15-minute token for browser-index upload | Prepaid |

Calling a prepaid tool from the free lane answers 402 with the load
path, never a dead end. Pricing: hosted MCP is prepaid packs of
$10/$20/$50/$100 at 100 T1 = $1, no subscription and no trial;
Local $29/month or $249/year.

## Docs & examples

- [Examples](examples/) — first search, batch queries, continuity notes.
- [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Support](SUPPORT.md)

## License

Documentation and examples in this repository: CC BY 4.0 (see LICENSE).
The Tier 1 Protocol product is commercial software; see pricing above.
This repo is the public docs/examples surface — product source is not
published here, and no source, patent, or trademark rights are granted.
See NOTICE.md.
