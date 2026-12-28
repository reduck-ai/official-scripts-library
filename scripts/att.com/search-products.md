# Search AT&T products

Automatically search AT&T products on att.com. Search the Shop results of AT&T's site search (att.com/search) by free-text query, one page of 15 results at a time. Returns query, page, url, currency, has_next_page and items in page order: phones, tablets and watches (the regular monthly installment price, and the card's offer as coupon, with its monthly price, when it needs a trade-in or a new line), accessories (one-time price and the price before discount), and the shop pages the search also lists (kind page, with no price). Each item has its kind, SKU id, name, brand, URL, image, offer badge, rating and review count. AT&T offers no filter or sort on this search and shows at most 4 pages; has_next_page is false on the last one, on a page past it and when nothing matches.

- Site: att.com
- Address: `reduck/att.com/search-products`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 15 results each. AT&T shows at most 4 pages; has_next_page says when to stop.
- `zipCode` (string, optional): A US ZIP code, as AT&T's location picker takes it. The search page names no place and shows no delivery, so ships_to stays null: get-product gives the delivery for the ZIP.

## Output

- `url` (string, required): The search page.
- `page` (integer, required): The page returned.
- `items` (array, required): The Shop results in page order.
- `query` (string, required): The query searched.
- `currency` (string, required): Currency code of every price (USD).
- `has_next_page` (boolean, required): True when the search shows a next page.

## FAQ

### What does "Search AT&T products" do?

Search the Shop results of AT&T's site search (att.com/search) by free-text query, one page of 15 results at a time. Returns query, page, url, currency, has_next_page and items in page order: phones, tablets and watches (the regular monthly installment price, and the card's offer as coupon, with its monthly price, when it needs a trade-in or a new line), accessories (one-time price and the price before discount), and the shop pages the search also lists (kind page, with no price). Each item has its kind, SKU id, name, brand, URL, image, offer badge, rating and review count. AT&T offers no filter or sort on this search and shows at most 4 pages; has_next_page is false on the last one, on a page past it and when nothing matches.

### How do I automatically search AT&T products on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/search-products

### Is there a att.com API to search AT&T products?

You do not need one. "Search AT&T products" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It only reads. It looks things up on att.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/search-products
