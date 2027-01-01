# List Beymen deals

Automatically list Beymen deals on beymen.com. List the reduced products of beymen.com (Türkiye): by default its Outlet, or one of its outlet sections given as tab. Returns tab, tabs (the outlet sections the site's menu lists, each with its name and id), page, total_count, total_pages, has_next_page, currency (TRY) and deals: each product with id, url, name, brand, price, list_price (the struck-through price), discount, coupon and promotions (the campaign prices the card shows, for The One members, a bank card or 2 or more items), images, sizes and stock. 48 products a page. An outlet section with no product returns an empty list.

- Site: beymen.com
- Address: `reduck/beymen.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beymen.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beymen.com/list_deals
```

## Input

- `tab` (string, optional): An outlet section, as an id from tabs, e.g. outlet-giyim-94378. Default: the whole Outlet (outlet-94377).
- `page` (integer, optional): Result page, 48 products a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `url` (string, optional)
- `total_count` (integer, optional)
- `total_pages` (integer, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Beymen deals" do?

List the reduced products of beymen.com (Türkiye): by default its Outlet, or one of its outlet sections given as tab. Returns tab, tabs (the outlet sections the site's menu lists, each with its name and id), page, total_count, total_pages, has_next_page, currency (TRY) and deals: each product with id, url, name, brand, price, list_price (the struck-through price), discount, coupon and promotions (the campaign prices the card shows, for The One members, a bank card or 2 or more items), images, sizes and stock. 48 products a page. An outlet section with no product returns an empty list.

### How do I automatically list Beymen deals on beymen.com?

Ask an AI agent connected to Reduck to run reduck/beymen.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/list_deals

### Is there a beymen.com API to list Beymen deals?

You do not need one. "List Beymen deals" drives the real beymen.com pages in a browser, so it works whether or not beymen.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_count, total_pages, has_next_page.

### Do I need to be logged in to beymen.com?

No. It only uses pages of beymen.com that are reachable without signing in.

### Does it change anything on beymen.com, or only read data?

It only reads. It looks things up on beymen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beymen.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beymen.com/list_deals
