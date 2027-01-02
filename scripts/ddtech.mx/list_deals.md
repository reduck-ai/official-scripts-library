# List DD Tech deals

Automatically list DD Tech deals on ddtech.mx. The products DD Tech (ddtech.mx), a Mexican computer and components store, marks "Con descuento" (discounted), with their price in Mexican pesos and the struck-through price before the discount, newest first as the store lists them. tabs lists the store's categories that hold discounted products, each with its count: pass one's id as tab to read that category only. Paged with page and limit.

- Site: ddtech.mx
- Address: `reduck/ddtech.mx/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ddtech.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/list_deals
```

## Input

- `tab` (string, optional): The id of one of tabs (a category path, e.g. "Componentes > Unidades SSD"). Default: every discounted product.
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `limit` (integer, optional): Products per page.

## Output

- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): Number of discounted products in this tab.
- `currency` (string, required): MXN
- `has_next_page` (boolean, required)
- `tab` (string | null, optional): The tab read, null for every discounted product.

## FAQ

### What does "List DD Tech deals" do?

The products DD Tech (ddtech.mx), a Mexican computer and components store, marks "Con descuento" (discounted), with their price in Mexican pesos and the struck-through price before the discount, newest first as the store lists them. tabs lists the store's categories that hold discounted products, each with its count: pass one's id as tab to read that category only. Paged with page and limit.

### How do I automatically list DD Tech deals on ddtech.mx?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/list_deals

### Is there a ddtech.mx API to list DD Tech deals?

You do not need one. "List DD Tech deals" drives the real ddtech.mx pages in a browser, so it works whether or not ddtech.mx offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to ddtech.mx?

No. It only uses pages of ddtech.mx that are reachable without signing in.

### Does it change anything on ddtech.mx, or only read data?

It only reads. It looks things up on ddtech.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ddtech.mx/list_deals
