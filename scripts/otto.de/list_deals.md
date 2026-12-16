# List OTTO deals

Automatically list OTTO deals on otto.de. List the reduced products of OTTO's sale page (otto.de/sale, "Angebote und Schnäppchen"): each product's name, brand, URL and id, images, price and the struck-through recommended retail price (UVP) in euros, whether the price is a starting price ("ab"), the deal label the tile shows (for example "nur heute") and its deal id, and the unit price. The page groups its products in sections (tabs), such as personal recommendations and the current seasonal deals; pass a tab id from tabs to read one section only. Tiles show no rating, stock or delivery line: those fields are null. The sections change with OTTO's campaigns and are personalised for the browser. When OTTO refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: otto.de
- Address: `reduck/otto.de/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/otto.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/otto.de/list_deals
```

## Input

- `tab` (string, optional): A section of the sale page, by its id from tabs (for example section-2). Omit for every section.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `tab` (string | null, optional)

## FAQ

### What does "List OTTO deals" do?

List the reduced products of OTTO's sale page (otto.de/sale, "Angebote und Schnäppchen"): each product's name, brand, URL and id, images, price and the struck-through recommended retail price (UVP) in euros, whether the price is a starting price ("ab"), the deal label the tile shows (for example "nur heute") and its deal id, and the unit price. The page groups its products in sections (tabs), such as personal recommendations and the current seasonal deals; pass a tab id from tabs to read one section only. Tiles show no rating, stock or delivery line: those fields are null. The sections change with OTTO's campaigns and are personalised for the browser. When OTTO refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list OTTO deals on otto.de?

Ask an AI agent connected to Reduck to run reduck/otto.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/otto.de/list_deals

### Is there a otto.de API to list OTTO deals?

You do not need one. "List OTTO deals" drives the real otto.de pages in a browser, so it works whether or not otto.de offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to otto.de?

No. It only uses pages of otto.de that are reachable without signing in.

### Does it change anything on otto.de, or only read data?

It only reads. It looks things up on otto.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/otto.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/otto.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/otto.de/list_deals
