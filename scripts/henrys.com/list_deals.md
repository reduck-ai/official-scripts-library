# List Henry's deals

Automatically list Henry's deals on henrys.com. List the products Henry's (henrys.com, Canada's camera store) sells now below their regular price, one page at a time, from a place of its Deals menu: by default On Sale & In Stock, or the tab you pass (Clearance, for example). Each deal has id, sku, url, name, price and list_price (the struck-through regular price) in CAD, savings, badge, images, availability, store_availability, rating, review_count and condition. tabs lists the places of the Deals menu with their id; those with products false are pages of offers, not product lists, and are refused as tab. A product without a struck-through price can appear in a clearance list; its list_price is null.

- Site: henrys.com
- Address: `reduck/henrys.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/henrys.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/henrys.com/list_deals
```

## Input

- `tab` (string, optional): The id of a place of the Deals menu, from tabs, for example /search?q=clearance-sale. Default: On Sale & In Stock.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order, as Henry's offers it.
- `per_page` (integer, optional): Results per page: 24, 36 or 48.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): CAD.
- `total_results` (integer | null, required)

## FAQ

### What does "List Henry's deals" do?

List the products Henry's (henrys.com, Canada's camera store) sells now below their regular price, one page at a time, from a place of its Deals menu: by default On Sale & In Stock, or the tab you pass (Clearance, for example). Each deal has id, sku, url, name, price and list_price (the struck-through regular price) in CAD, savings, badge, images, availability, store_availability, rating, review_count and condition. tabs lists the places of the Deals menu with their id; those with products false are pages of offers, not product lists, and are refused as tab. A product without a struck-through price can appear in a clearance list; its list_price is null.

### How do I automatically list Henry's deals on henrys.com?

Ask an AI agent connected to Reduck to run reduck/henrys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/list_deals

### Is there a henrys.com API to list Henry's deals?

You do not need one. "List Henry's deals" drives the real henrys.com pages in a browser, so it works whether or not henrys.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, per_page.

### What does it return?

It returns tab, page, tabs, deals, currency, total_results.

### Do I need to be logged in to henrys.com?

No. It only uses pages of henrys.com that are reachable without signing in.

### Does it change anything on henrys.com, or only read data?

It only reads. It looks things up on henrys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/henrys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/henrys.com/list_deals
