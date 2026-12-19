# List Carrefour Spain deals

Automatically list Carrefour Spain deals on carrefour.es. List the products of Carrefour.es's Oportunidades page (its outlet, in the main menu), 24 a page, in the site's order. tabs lists the page and its sections (for example Oportunidades en TV & Sonido, Oportunidades en Juguetes), each with its id; pass one back as tab to read that section only. Each deal has its product id, barcode, link (Get Carrefour Spain product takes it), name, brand, price in euros and the struck-through price before the discount, unit price, badges with the first as deal_label (for example Stock fuera, Envío gratis), pictures, the card's delivery and pickup lines, seller, the price of other sellers' offers and its category. list_price is null when the card shows no struck-through price: some outlet products are only marked Stock fuera. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). An unknown tab is refused with the list of the sections online. When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

- Site: carrefour.es
- Address: `reduck/carrefour.es/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.es/list_deals
```

## Input

- `tab` (string, optional): A section id from tabs, e.g. "cat10655035". Omit for the whole Oportunidades page.
- `page` (integer, optional): Page of 24, from 1.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Carrefour Spain deals" do?

List the products of Carrefour.es's Oportunidades page (its outlet, in the main menu), 24 a page, in the site's order. tabs lists the page and its sections (for example Oportunidades en TV & Sonido, Oportunidades en Juguetes), each with its id; pass one back as tab to read that section only. Each deal has its product id, barcode, link (Get Carrefour Spain product takes it), name, brand, price in euros and the struck-through price before the discount, unit price, badges with the first as deal_label (for example Stock fuera, Envío gratis), pictures, the card's delivery and pickup lines, seller, the price of other sellers' offers and its category. list_price is null when the card shows no struck-through price: some outlet products are only marked Stock fuera. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). An unknown tab is refused with the list of the sections online. When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

### How do I automatically list Carrefour Spain deals on carrefour.es?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/list_deals

### Is there a carrefour.es API to list Carrefour Spain deals?

You do not need one. "List Carrefour Spain deals" drives the real carrefour.es pages in a browser, so it works whether or not carrefour.es offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to carrefour.es?

No. It only uses pages of carrefour.es that are reachable without signing in.

### Does it change anything on carrefour.es, or only read data?

It only reads. It looks things up on carrefour.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.es/list_deals
