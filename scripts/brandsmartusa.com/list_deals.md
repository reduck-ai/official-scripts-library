# List BrandsMart USA deals

Automatically list BrandsMart USA deals on brandsmartusa.com. List the products of BrandsMart USA's deals pages (brandsmartusa.com): its Sale page by default, or its Clearance page with tab "clearance". Returns tab, tabs (the deals pages of the site's menu, with the id that tab takes), page, has_next_page, currency (USD) and deals: url, handle, name, brand, price, list_price (the struck-through price), savings (the "Save $…" label), badges (Sale, Clearance), availability, delivery, shipping_price, images. 24 products a page, with the site's sort. Some products of these pages show no struck-through price: list_price is then null.

- Site: brandsmartusa.com
- Address: `reduck/brandsmartusa.com/list_deals`
- Updated: 2027-01-01 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brandsmartusa.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, as tabs gives it: sale (the default) or clearance.
- `page` (integer, optional): Page of 24 products. has_next_page says when to stop.
- `sort` (string, optional): The site's sort: most-relevant, best-selling, title-ascending, title-descending, price-ascending, price-descending, created-ascending (oldest first), created-descending (newest first). Default: the page's own order.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_products` (integer | null, optional): The product count the page states. Null when it states none.

## FAQ

### What does "List BrandsMart USA deals" do?

List the products of BrandsMart USA's deals pages (brandsmartusa.com): its Sale page by default, or its Clearance page with tab "clearance". Returns tab, tabs (the deals pages of the site's menu, with the id that tab takes), page, has_next_page, currency (USD) and deals: url, handle, name, brand, price, list_price (the struck-through price), savings (the "Save $…" label), badges (Sale, Clearance), availability, delivery, shipping_price, images. 24 products a page, with the site's sort. Some products of these pages show no struck-through price: list_price is then null.

### How do I automatically list BrandsMart USA deals on brandsmartusa.com?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/list_deals

### Is there a brandsmartusa.com API to list BrandsMart USA deals?

You do not need one. "List BrandsMart USA deals" drives the real brandsmartusa.com pages in a browser, so it works whether or not brandsmartusa.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_products.

### Do I need to be logged in to brandsmartusa.com?

No. It only uses pages of brandsmartusa.com that are reachable without signing in.

### Does it change anything on brandsmartusa.com, or only read data?

It only reads. It looks things up on brandsmartusa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brandsmartusa.com/list_deals
