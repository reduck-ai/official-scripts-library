# List Cash Converters UK deals

Automatically list Cash Converters UK deals on cashconverters.co.uk. List the items Cash Converters UK sells below their earlier price: the shop's "Is on sale" filter, across the whole shop or in one main category. Returns one page of 24: tab, page, total_results, has_next_page, currency (GBP), tabs (the places to read: the whole sale, and each main category with the count the site's category filter shows, by id) and deals (id, url, name, price, list_price (the struck-through "was" price), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line), ships_to, category, brand, store). Pass a tab's id back as tab to read that category only. deals is empty when nothing is on sale in that place.

- Site: cashconverters.co.uk
- Address: `reduck/cashconverters.co.uk/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: on-sale (the whole shop, the default) or category:<id> (one main category).
- `page` (integer, optional): Result page, 24 items a page.
- `sort` (string, optional): Sort order: default (best match), newest, price (low to high), price,desc, name, name,desc, condition,desc, markdown,desc (biggest markdown first).

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Cash Converters UK deals" do?

List the items Cash Converters UK sells below their earlier price: the shop's "Is on sale" filter, across the whole shop or in one main category. Returns one page of 24: tab, page, total_results, has_next_page, currency (GBP), tabs (the places to read: the whole sale, and each main category with the count the site's category filter shows, by id) and deals (id, url, name, price, list_price (the struck-through "was" price), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line), ships_to, category, brand, store). Pass a tab's id back as tab to read that category only. deals is empty when nothing is on sale in that place.

### How do I automatically list Cash Converters UK deals on cashconverters.co.uk?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/list_deals

### Is there a cashconverters.co.uk API to list Cash Converters UK deals?

You do not need one. "List Cash Converters UK deals" drives the real cashconverters.co.uk pages in a browser, so it works whether or not cashconverters.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to cashconverters.co.uk?

No. It only uses pages of cashconverters.co.uk that are reachable without signing in.

### Does it change anything on cashconverters.co.uk, or only read data?

It only reads. It looks things up on cashconverters.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.co.uk/list_deals
