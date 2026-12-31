# List Bing Lee deals

Automatically list Bing Lee deals on binglee.com.au. List the products Bing Lee (binglee.com.au, Australia) sells now below their ticket price, 24 a page: each product's id and link, model number, name, brand, price in Australian dollars, struck-through ticket price, when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, labels, picture, rating and review count. Without a tab, it covers every reduced product of the shop. tabs lists the shop's deals and clearance pages of the moment (for example Boxing Day Sale): pass the id of one as tab to read its reduced products only. A page of a sale that is over, or whose products show no ticket price, returns an empty list. Optional: the shop's sort orders and its filters (type, category, brand, in stock). The sold-out products are left out, as the shop shows no ticket price on them.

- Site: binglee.com.au
- Address: `reduck/binglee.com.au/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/binglee.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit it for every reduced product of the shop.
- `page` (integer, optional)
- `sort` (string, optional): One of the shop's own orders.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call, e.g. brandName:Dyson, hasStockOnHand:true. Two values of one filter give the products that have either.

## Output

- `tab` (string | null, required): The name of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): The filters the shop offers for these results, with their values.

## FAQ

### What does "List Bing Lee deals" do?

List the products Bing Lee (binglee.com.au, Australia) sells now below their ticket price, 24 a page: each product's id and link, model number, name, brand, price in Australian dollars, struck-through ticket price, when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, labels, picture, rating and review count. Without a tab, it covers every reduced product of the shop. tabs lists the shop's deals and clearance pages of the moment (for example Boxing Day Sale): pass the id of one as tab to read its reduced products only. A page of a sale that is over, or whose products show no ticket price, returns an empty list. Optional: the shop's sort orders and its filters (type, category, brand, in stock). The sold-out products are left out, as the shop shows no ticket price on them.

### How do I automatically list Bing Lee deals on binglee.com.au?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/list_deals

### Is there a binglee.com.au API to list Bing Lee deals?

You do not need one. "List Bing Lee deals" drives the real binglee.com.au pages in a browser, so it works whether or not binglee.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, total, filters, currency, has_next_page.

### Do I need to be logged in to binglee.com.au?

No. It only uses pages of binglee.com.au that are reachable without signing in.

### Does it change anything on binglee.com.au, or only read data?

It only reads. It looks things up on binglee.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/binglee.com.au/list_deals
