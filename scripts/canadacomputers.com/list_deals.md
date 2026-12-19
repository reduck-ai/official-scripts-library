# List Canada Computers deals

Automatically list Canada Computers deals on canadacomputers.com. List the reduced products of canadacomputers.com's deals pages, 12 per page: Clearance by default, or Open Box Products (tab openbox). Each deal has its id, item code, url, name, price, the struck-through price before the discount, the saving the store states, the extra saving members get, rating, review count, picture, online and in-store availability, and free shipping, with prices in CAD. Also returns the tabs, the page's filters and sorts, total_results and has_next_page. Open Box Products also lists open-box items with no saving: their list_price is null. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: canadacomputers.com
- Address: `reduck/canadacomputers.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadacomputers.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/list_deals
```

## Input

- `tab` (string, optional): The deals page, by its id from tabs: clearance (Clearance, the default) or openbox (Open Box Products).
- `page` (integer, optional): Page of 12 deals. has_next_page says when to stop.
- `sort` (string, optional): A sort id from sorts of an earlier call, e.g. product.price.asc.
- `filters` (array, optional): Filters as facet:value, one value per facet, from filters of an earlier call.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `sorts` (array, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Canada Computers deals" do?

List the reduced products of canadacomputers.com's deals pages, 12 per page: Clearance by default, or Open Box Products (tab openbox). Each deal has its id, item code, url, name, price, the struck-through price before the discount, the saving the store states, the extra saving members get, rating, review count, picture, online and in-store availability, and free shipping, with prices in CAD. Also returns the tabs, the page's filters and sorts, total_results and has_next_page. Open Box Products also lists open-box items with no saving: their list_price is null. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Canada Computers deals on canadacomputers.com?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/list_deals

### Is there a canadacomputers.com API to list Canada Computers deals?

You do not need one. "List Canada Computers deals" drives the real canadacomputers.com pages in a browser, so it works whether or not canadacomputers.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, filters, currency, has_next_page, total_results.

### Do I need to be logged in to canadacomputers.com?

No. It only uses pages of canadacomputers.com that are reachable without signing in.

### Does it change anything on canadacomputers.com, or only read data?

It only reads. It looks things up on canadacomputers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadacomputers.com/list_deals
