# Search bug.co.il products

Automatically search bug.co.il products on bug.co.il. Search the Israeli electronics store BUG (bug.co.il) by free text, with its sort orders and paging. Returns one page of results (about 30 a page): each with its id, URL, name, brand, price in shekels, the price before a discount when the card shows one, the lower price for members of the store's free club (coupon, and member_price as a number) when the card shows one, its picture and its sticker. has_next_page says when a next page exists. A search with no match returns an empty list. When the site answers a search with a product page, that one product is returned. Cards show no rating, reviews, stock or delivery line: those fields are then null.

- Site: bug.co.il
- Address: `reduck/bug.co.il/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bug.co.il/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bug.co.il/search-products
```

## Input

- `query` (string, required): Free-text search, in Hebrew or English (a product, a brand or a catalogue number).
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the site's "sort by" list: xl (best match, the default), n (newest), etc (price high to low), cte (price low to high), h (hottest).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ILS: every price is in shekels.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search bug.co.il products" do?

Search the Israeli electronics store BUG (bug.co.il) by free text, with its sort orders and paging. Returns one page of results (about 30 a page): each with its id, URL, name, brand, price in shekels, the price before a discount when the card shows one, the lower price for members of the store's free club (coupon, and member_price as a number) when the card shows one, its picture and its sticker. has_next_page says when a next page exists. A search with no match returns an empty list. When the site answers a search with a product page, that one product is returned. Cards show no rating, reviews, stock or delivery line: those fields are then null.

### How do I automatically search bug.co.il products on bug.co.il?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/search-products

### Is there a bug.co.il API to search bug.co.il products?

You do not need one. "Search bug.co.il products" drives the real bug.co.il pages in a browser, so it works whether or not bug.co.il offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to bug.co.il?

No. It only uses pages of bug.co.il that are reachable without signing in.

### Does it change anything on bug.co.il, or only read data?

It only reads. It looks things up on bug.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bug.co.il/search-products
