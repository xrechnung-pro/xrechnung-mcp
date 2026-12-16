# XRechnung Pro MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-xrechnung-pro-xrechnung-mcp-bb255bdc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-xrechnung-pro-xrechnung-mcp-bb255bdc)

Remote MCP server for German e-invoices (E-Rechnung). An AI agent can create, validate and check invoices in the formats that German law and public authorities require: **XRechnung 3.0.2 (UBL)** and **ZUGFeRD / Factur-X (EN 16931, PDF/A-3)**. Every created file is checked with the official KoSIT validator before it is delivered.

- Endpoint: `https://xrechnung-pro.de/mcp` (Streamable HTTP, stateless)
- No key needed for the free quota: 3 invoices per month, validation and Leitweg-ID checks are always free
- Official MCP Registry: `de.xrechnung-pro/e-rechnung`
- Guide (German): https://xrechnung-pro.de/ki-agenten
- OpenAPI for the same functions over plain HTTP: https://xrechnung-pro.de/openapi.json

This repository holds documentation and examples only. The service runs at [xrechnung-pro.de](https://xrechnung-pro.de).

## Why

From 1 January 2025 every business in Germany must be able to receive e-invoices. Sending becomes mandatory for B2B from 1 January 2027 (prior-year turnover above 800,000 EUR) and for everyone from 1 January 2028. Invoices to public authorities already need an XRechnung with a Leitweg-ID. A PDF made in Word is not an e-invoice. This server lets an assistant produce a valid one from a few fields.

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `create_e_invoice` | Builds a ZUGFeRD PDF and an XRechnung XML from structured data and returns download links (valid 30 minutes). Supports 19 / 7 / 0 % VAT, Kleinunternehmer (§ 19 UStG), reverse charge (§ 13b UStG), intra-EU supply, export, public authorities with Leitweg-ID, partial invoices. Also correction and cancellation invoices (`typeCode` 384 with `precedingNumber`, negative quantities). The PDF carries a GiroCode (EPC QR code) for payment by banking app. | 3 per month free, then paid |
| `validate_e_invoice` | Checks an XRechnung (UBL or CII) or a ZUGFeRD / Factur-X PDF with the KoSIT validator and explains every error in German, with a link to a page per rule (https://xrechnung-pro.de/fehler). | free |
| `check_leitweg_id` | Checks structure and check digits of a Leitweg-ID. | free |
| `get_account_status` | Prices, remaining free quota, plan and credits. | free |
| `start_purchase` | Starts a purchase for the user and returns a Stripe checkout link. | |
| `get_purchase_status` | Tells whether the purchase is paid and returns the API key once. | |

## Connect

Claude Code:

```bash
claude mcp add --transport http xrechnung-pro https://xrechnung-pro.de/mcp
```

Cursor, VS Code and other clients that read an `mcpServers` block:

```json
{
  "mcpServers": {
    "xrechnung-pro": {
      "url": "https://xrechnung-pro.de/mcp"
    }
  }
}
```

With an API key (optional, lifts the free limit):

```json
{
  "mcpServers": {
    "xrechnung-pro": {
      "url": "https://xrechnung-pro.de/mcp",
      "headers": { "Authorization": "Bearer xr_live_..." }
    }
  }
}
```

Try it without any client:

```bash
curl -s https://xrechnung-pro.de/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Related

- [xrechnung-fehlercodes](https://github.com/xrechnung-pro/xrechnung-fehlercodes): German explanations for 307 validation rules (BR-DE, BR-CO, PEPPOL), as JSON and CSV.

## Example prompts

- "Create an e-invoice from Elektro Nord GmbH to Kunde Bau GmbH: 7.5 hours electrical installation at 64.50 EUR, 19 % VAT, due in 14 days."
- "Is this XRechnung valid? If not, tell me what to fix." (attach the XML)
- "Check the Leitweg-ID 04011000-1234512345-06."

A complete request for `create_e_invoice` is in [examples/create_e_invoice.json](examples/create_e_invoice.json).

## Prices

| | Price | |
|---|---|---|
| Free | 0 EUR | 3 invoices per month, no account |
| Pack of 10 | 4.90 EUR plus 19 % VAT (5.83 EUR) | one-time, does not expire |
| Pro | 19 EUR per year plus 19 % VAT (22.61 EUR) | unlimited invoices, archive, export |

An agent can buy for its user with `start_purchase`: the user pays on a Stripe page, the agent receives an API key. Current prices are always in `get_account_status` and on https://xrechnung-pro.de/preise.

## Privacy

Without an account the invoice content is not stored. Download links expire after 30 minutes. Privacy policy (German): https://xrechnung-pro.de/datenschutz

## Contact

info@xrechnung-pro.de
