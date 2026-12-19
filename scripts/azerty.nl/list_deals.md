# List Azerty.nl sale products

Automatically list Azerty.nl sale products on azerty.nl. List the products of Azerty.nl's Sale page (Aanbiedingen, kortingen en deals), one page at a time, with the shop's sort orders and page size: each product's URL, article number, name, short specifications, price in euros with and without VAT, the former price when the card shows one, picture, delivery line and labels (Sale, Kersttip). The Sale cards show no price before the discount, so list_price is usually null. tabs lists the sections the Sale page links to (for example voordeelbundels for bundles, kerst for Christmas gifts); pass a tab's id to read that section. An unknown section fails with cause "not_found". When Azerty refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: azerty.nl
- Address: `reduck/azerty.nl/list_deals`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/azerty.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/azerty.nl/list_deals
```

## Input

- `tab` (string, optional): A section of the Sale page, by its id from tabs, for example sale (all), voordeelbundels (bundles) or kerst (Christmas gifts). Default: sale.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: popularity (the shop's default), newest, price_asc, price_desc, name_asc, name_desc.
- `limit` (integer, optional): Products per page: 12, 24 or 36.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Azerty.nl sale products" do?

List the products of Azerty.nl's Sale page (Aanbiedingen, kortingen en deals), one page at a time, with the shop's sort orders and page size: each product's URL, article number, name, short specifications, price in euros with and without VAT, the former price when the card shows one, picture, delivery line and labels (Sale, Kersttip). The Sale cards show no price before the discount, so list_price is usually null. tabs lists the sections the Sale page links to (for example voordeelbundels for bundles, kerst for Christmas gifts); pass a tab's id to read that section. An unknown section fails with cause "not_found". When Azerty refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Azerty.nl sale products on azerty.nl?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/list_deals

### Is there a azerty.nl API to list Azerty.nl sale products?

You do not need one. "List Azerty.nl sale products" drives the real azerty.nl pages in a browser, so it works whether or not azerty.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to azerty.nl?

No. It only uses pages of azerty.nl that are reachable without signing in.

### Does it change anything on azerty.nl, or only read data?

It only reads. It looks things up on azerty.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/azerty.nl/list_deals
