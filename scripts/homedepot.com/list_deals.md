# List Home Depot deals

Automatically list Home Depot deals on homedepot.com. List the products of the deal sections of homedepot.com's Savings Center (Shop All Savings, Tool Deals, Bath Deals and others), 24 per page: each product's itemId, name, brand, URL, pictures, price in USD, the price before the discount and the saving, rating, review count, and its pickup and delivery lines. Without a tab, it reads the first section. Returns the sections as tabs: pass the id of one as tab to read it. A section also lists products at their regular price: their list price is null. Pass next_cursor back as cursor for the next page; it is null after the last page.

- Site: homedepot.com
- Address: `reduck/homedepot.com/list_deals`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com/list_deals
```

## Input

- `tab` (string, optional): A deal section, by its id from tabs (for example 5yc1vZ1z1zuqf). Omit for the first section.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `url` (string, required): The Home Depot page that lists these products.
- `tabs` (array, required): The deal sections of the Savings Center that list products.
- `deals` (array, required): The products of the section's page, 24 at most. A product the section lists at its regular price has no list price.
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional): The id of the section these deals are from.
- `total` (integer | null, optional): The number of products Home Depot reports for the section.
- `currency` (string, optional): ISO 4217 code of the prices: USD.

## FAQ

### What does "List Home Depot deals" do?

List the products of the deal sections of homedepot.com's Savings Center (Shop All Savings, Tool Deals, Bath Deals and others), 24 per page: each product's itemId, name, brand, URL, pictures, price in USD, the price before the discount and the saving, rating, review count, and its pickup and delivery lines. Without a tab, it reads the first section. Returns the sections as tabs: pass the id of one as tab to read it. A section also lists products at their regular price: their list price is null. Pass next_cursor back as cursor for the next page; it is null after the last page.

### How do I automatically list Home Depot deals on homedepot.com?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/list_deals

### Is there a homedepot.com API to list Home Depot deals?

You do not need one. "List Home Depot deals" drives the real homedepot.com pages in a browser, so it works whether or not homedepot.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, currency, next_cursor.

### Do I need to be logged in to homedepot.com?

No. It only uses pages of homedepot.com that are reachable without signing in.

### Does it change anything on homedepot.com, or only read data?

It only reads. It looks things up on homedepot.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com/list_deals
