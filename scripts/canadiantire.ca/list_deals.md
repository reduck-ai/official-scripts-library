# List Canadian Tire deals

Automatically list Canadian Tire deals on canadiantire.ca. List the reduced products of canadiantire.ca's deals pages, one page of 50 at a time: Weekly Deals by default, or Clearance with tab "clearance". Each deal has id, url, name, brand, price, list_price (the price before the deal), price_message ("Save 41% ($90.00)"), sale_ends, images, rating, review_count, availability (the stock line of the store nearest the browser), store_quantity, badges and sku_number. Returns the tabs, result_count and has_next_page; pass page for the next page. A deals page with no deal today returns an empty list. When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

- Site: canadiantire.ca
- Address: `reduck/canadiantire.ca/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadiantire.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/list_deals
```

## Input

- `tab` (string, optional): The deals page, by its id from tabs: weekly-deals (Weekly Deals, the default) or clearance (Clearance).
- `page` (integer, optional): Page of the list, 1 first. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `store_id` (string | null, optional)
- `result_count` (number | null, optional)

## FAQ

### What does "List Canadian Tire deals" do?

List the reduced products of canadiantire.ca's deals pages, one page of 50 at a time: Weekly Deals by default, or Clearance with tab "clearance". Each deal has id, url, name, brand, price, list_price (the price before the deal), price_message ("Save 41% ($90.00)"), sale_ends, images, rating, review_count, availability (the stock line of the store nearest the browser), store_quantity, badges and sku_number. Returns the tabs, result_count and has_next_page; pass page for the next page. A deals page with no deal today returns an empty list. When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

### How do I automatically list Canadian Tire deals on canadiantire.ca?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/list_deals

### Is there a canadiantire.ca API to list Canadian Tire deals?

You do not need one. "List Canadian Tire deals" drives the real canadiantire.ca pages in a browser, so it works whether or not canadiantire.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, store_id, result_count, has_next_page.

### Do I need to be logged in to canadiantire.ca?

No. It only uses pages of canadiantire.ca that are reachable without signing in.

### Does it change anything on canadiantire.ca, or only read data?

It only reads. It looks things up on canadiantire.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadiantire.ca/list_deals
