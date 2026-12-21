> This repo contains the public manifest/docs for a hosted service — the server code lives in the Velora app, not in this repo.

# Velora — Argentine Commerce MCP

> **Status:** portfolio project. Velora has no customers and no real business volume — it is a working build that shows what the toolkit can do. The hosted server (`somosvelora.com/api/mcp`, API key required) is deployed on Google Cloud Run. `tools.somosvelora.com` is a separate free, public demo with fictional data and no auth.

**A hosted, multi-capability commerce toolkit for Argentina — AFIP invoicing, MercadoPago, logistics, catalog and WhatsApp behind one authenticated endpoint.**

Velora is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI agents tools to operate commerce in Argentina: fiscal invoicing (AFIP/ARCA), payments (MercadoPago), logistics (Andreani / PedidosYa), catalog, cash register, and WhatsApp messaging — authenticated and tenant-isolated.

> Other AFIP MCP servers exist (some emit invoices, some only search the docs). Velora's angle is the **bundle**: fiscal is one of several commerce rails — payments, logistics, catalog, messaging — exposed through a single hosted, authenticated endpoint, so an agent can run a whole Argentine business, not just invoicing.

## Endpoint

```
https://somosvelora.com/api/mcp
```

Transport: streamable HTTP. Auth: API key (per-tenant HMAC) or OAuth 2.1 (WorkOS bearer). Any MCP client — Claude, OpenAI, Gemini, Cursor, or your own agent — consumes the same endpoint.

**Free; no paid plans.** Velora is a portfolio project, not a commercial service — the fiscal and pure tools run no LLM on the server side, so it stays cheap to keep open.

## Connect

Point any MCP client that supports a remote **streamable HTTP** server at the endpoint, with your credentials as headers:

```jsonc
{
  "mcpServers": {
    "velora": {
      "type": "http",
      "url": "https://somosvelora.com/api/mcp",
      "headers": {
        "X-API-Key": "<your-key>",
        "X-Business-Id": "<your-business-id>"
      }
    }
  }
}
```

The exact config key (`type`/`transport`) varies by client — use your client's remote/HTTP MCP server format. Request access at [somosvelora.com](https://somosvelora.com).

The pure fiscal helpers (`validate_cuit`, `split_iva`, and the rest) are also available **without authentication** at `https://somosvelora.com/api/mcp/public` (9 tools). For a no-key demo of the full tool surface with fictional data, see [tools.somosvelora.com](https://tools.somosvelora.com) ([source](https://github.com/crossi-dev/velora-mcp-demo)).

## Tool packs

| Pack | What it does |
|------|--------------|
| **Fiscal (AFIP/ARCA)** | `emit_invoice` (Factura A/B/C + Consumidor Final; built to issue a real CAE once a business completes ARCA onboarding), `consultar_comprobante` / `consultar_padron` (invoice + taxpayer lookup), `get_fiscal_readiness`. `emit_nota` (NC/ND): **sandbox only today — real credit/debit-note emission is in progress.** |
| **Pure (always on)** | `validate_cuit`, `validate_cuil`, `validate_cbu`, `build_afip_qr`, `format_ars`, `to_afip_date`, `split_iva`, `describe_invoice_type`, `parse_ar_amount` |
| **Payments** | MercadoPago links, tracked payments, payment-intent status |
| **Logistics** | quote / create / track shipments (Andreani, PedidosYa) |
| **Catalog & Stock** | create / edit / delete products, stock load, bulk price update |
| **Sales & Cash** | register sales, returns, cash-register movements and balance |
| **Customers & Suppliers** | find / upsert customers, supplier management |
| **Messaging** | WhatsApp text & template sends |
| **Reports** | `query_sales` — sales analytics |
| **Connection** | `connection_status` — per-integration setup state (call this first) |

> **Maturity / what works today.** The Pure tools are local computations with no external calls. `emit_invoice` (Factura A/B/C + Consumidor Final) and the lookup tools call AFIP/ARCA's web services (WSAA + WSFE, padrón). `emit_nota` (NC/ND) currently emits in **sandbox only** — real credit/debit-note emission is not yet wired (it returns `sandbox: true`, never a fake CAE). Payments, Logistics and Messaging are real tools that require **per-tenant credential onboarding** (connect MercadoPago / Andreani / WhatsApp) — until a tenant connects them they return demo data or fail gracefully, so don't wire them into a production flow before onboarding. `emit_invoice` issues a real CAE only once ARCA onboarding is complete (check with `get_fiscal_readiness`); otherwise it returns a clearly-flagged sandbox response (`sandbox: true`), never a fake CAE presented as real.

Full machine-readable catalog — list every tool with a `tools/list` call against the public endpoint (no auth):

```bash
curl -s https://somosvelora.com/api/mcp/public \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Why a managed layer

AFIP's web services (WSAA + WSFE) are notoriously painful: attached PKCS#7 CMS signing, weak-DH TLS handshakes, per-CUIT certificate and token management, and a stream of new resolutions (e.g. RG 5616). Velora absorbs all of it behind clean, agent-native tool calls so you don't reimplement the fiscal stack — the same reason developers reach for managed layers over government tax APIs elsewhere in LATAM.

## Status

- ✅ AFIP invoicing is built to issue a real CAE once a business completes ARCA onboarding, and returns a flagged sandbox response before that.
- ✅ The pure validation/formatting tools are public and need no auth (`/api/mcp/public`).
- 🔧 Payments, logistics & messaging require per-tenant credential onboarding (see **Maturity** above).
- No customers and no real business volume — Velora is a portfolio project.

## Links

- Site: [somosvelora.com](https://somosvelora.com)
- Public demo (fictional data, no auth): [tools.somosvelora.com](https://tools.somosvelora.com)
- Blog (AFIP integration field notes): [somosvelora.com/blog](https://somosvelora.com/blog)

---

This repository is the public manifest and documentation for the Velora MCP server. The server itself is hosted; this repo carries the `server.json` registry manifest and connection docs.

> Built by directing Claude Code — scoped, generated, and verified at runtime. The method is the point — the same one behind 3 fixes merged into [Mastra](https://github.com/mastra-ai/mastra) (30k★ TS AI-agent framework): [#19604](https://github.com/mastra-ai/mastra/pull/19604), [#19610](https://github.com/mastra-ai/mastra/pull/19610), [#19675](https://github.com/mastra-ai/mastra/pull/19675).
