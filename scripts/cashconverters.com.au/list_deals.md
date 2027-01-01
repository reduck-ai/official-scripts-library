# List Cash Converters Australia deals

Automatically list Cash Converters Australia deals on cashconverters.com.au. List the second-hand items Cash Converters Australia (cashconverters.com.au) sells below their earlier price: the shop's "Is on sale" filter, across the whole shop or in one main category. Returns one page of 24: tab, page, total_results, has_next_page, currency (AUD), tabs (the places to read: the whole sale, and each main category with its count of items on sale, by id) and deals (id, url, name, price, list_price (the struck-through "was" price), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line), ships_to, item_type, category, brand, store, has_authenticity_certificate). Pass a tab's id back as tab to read that category only. The sort markdown,desc gives the biggest markdowns first. deals is empty when nothing is on sale in that place. Every item is a single used item, so rating and review_count are always null.

- Site: cashconverters.com.au
- Address: `reduck/cashconverters.com.au/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: on-sale (the whole shop, the default) or category:<id> (one main category).
- `page` (integer, optional): Result page, 24 items a page.
- `sort` (string, optional): Sort order: default (best match), newest (newest listed), price (low to high), price,desc (high to low), name (title A-Z), name,desc (title Z-A), condition,desc (best condition first), markdown,desc (biggest markdown first).

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Cash Converters Australia deals" do?

List the second-hand items Cash Converters Australia (cashconverters.com.au) sells below their earlier price: the shop's "Is on sale" filter, across the whole shop or in one main category. Returns one page of 24: tab, page, total_results, has_next_page, currency (AUD), tabs (the places to read: the whole sale, and each main category with its count of items on sale, by id) and deals (id, url, name, price, list_price (the struck-through "was" price), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line), ships_to, item_type, category, brand, store, has_authenticity_certificate). Pass a tab's id back as tab to read that category only. The sort markdown,desc gives the biggest markdowns first. deals is empty when nothing is on sale in that place. Every item is a single used item, so rating and review_count are always null.

### How do I automatically list Cash Converters Australia deals on cashconverters.com.au?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/list_deals

### Is there a cashconverters.com.au API to list Cash Converters Australia deals?

You do not need one. "List Cash Converters Australia deals" drives the real cashconverters.com.au pages in a browser, so it works whether or not cashconverters.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to cashconverters.com.au?

No. It only uses pages of cashconverters.com.au that are reachable without signing in.

### Does it change anything on cashconverters.com.au, or only read data?

It only reads. It looks things up on cashconverters.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.com.au/list_deals
