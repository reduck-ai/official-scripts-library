# List Arcaplanet online deals

Automatically list Arcaplanet online deals on arcaplanet.it. The online promotions of arcaplanet.it, the Italian pet shop. tabs lists each promotion of its offers page (Offerte cibo e accessori per animali), with its title as the page writes it (often with its end date) and its id. deals lists the products of one promotion, 20 a page: the first promotion of the page, or the one tab names. Each deal has its id (the variant id get-product takes), url, name, brand, price, the struck price and badge when the card shows them, price per unit, picture, delivery line, stock flag and Trustpilot rating. Some promotions lower the price of each product, others give a discount on a second item: the struck price is then null.

- Site: arcaplanet.it
- Address: `reduck/arcaplanet.it/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcaplanet.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion, from tabs. Default: the first promotion of the offers page.
- `page` (integer, optional): Page of the promotion's products, 20 a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Arcaplanet online deals" do?

The online promotions of arcaplanet.it, the Italian pet shop. tabs lists each promotion of its offers page (Offerte cibo e accessori per animali), with its title as the page writes it (often with its end date) and its id. deals lists the products of one promotion, 20 a page: the first promotion of the page, or the one tab names. Each deal has its id (the variant id get-product takes), url, name, brand, price, the struck price and badge when the card shows them, price per unit, picture, delivery line, stock flag and Trustpilot rating. Some promotions lower the price of each product, others give a discount on a second item: the struck price is then null.

### How do I automatically list Arcaplanet online deals on arcaplanet.it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/list_deals

### Is there a arcaplanet.it API to list Arcaplanet online deals?

You do not need one. "List Arcaplanet online deals" drives the real arcaplanet.it pages in a browser, so it works whether or not arcaplanet.it offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to arcaplanet.it?

No. It only uses pages of arcaplanet.it that are reachable without signing in.

### Does it change anything on arcaplanet.it, or only read data?

It only reads. It looks things up on arcaplanet.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcaplanet.it/list_deals
