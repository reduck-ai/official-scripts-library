# Search dealnews deals

Automatically search dealnews deals on dealnews.com. Searches the deals of dealnews (dealnews.com) by free-text query, one page at a time as the site pages them (20 to 40 a page), with its sort (featured, most recent, popularity, price low to high, best match) and one of its filters (a category, store, brand, offer type or facet such as Refurbished, by the id from refinements). Each item: deal id, name, dealnews page, link to the store, store, price line as written, price (rounded as the card shows it, and exact) and price before as numbers when it is one product, the coupon the price needs with its codes, shipping line and price, condition such as Open-Box, whether it is expired, badges, verified time, picture and write-up. The price already counts the coupon. Also returns the number of offers, the filters of this search with their counts, and next_cursor. A query with no match returns items empty. The site has no delivery place to choose: deals are for the United States.

- Site: dealnews.com
- Address: `reduck/dealnews.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealnews.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealnews.com/search-products
```

## Input

- `query` (string, required): The words to search, as typed in the dealnews search box.
- `sort` (string, optional): featured (the site's default), time (most recent), hotness (popularity), price (low to high), best_match.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinement` (string, optional): A filter by its id from refinements of an earlier call with the same query (a category, store, brand, offer type or facet, e.g. c142/Electronics or c142/Electronics/f9/Refurbished). Each id already holds the filters of the call it came from: pass one id.

## Output

- `url` (string, required): The dealnews page read.
- `items` (array, required): The deals of the page, in its order.
- `query` (string, required): The query searched.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page; null on the last page.
- `refinements` (array, required): The filters this search offers.
- `total_results` (integer | null, optional): The number of offers the page counts for this search.

## FAQ

### What does "Search dealnews deals" do?

Searches the deals of dealnews (dealnews.com) by free-text query, one page at a time as the site pages them (20 to 40 a page), with its sort (featured, most recent, popularity, price low to high, best match) and one of its filters (a category, store, brand, offer type or facet such as Refurbished, by the id from refinements). Each item: deal id, name, dealnews page, link to the store, store, price line as written, price (rounded as the card shows it, and exact) and price before as numbers when it is one product, the coupon the price needs with its codes, shipping line and price, condition such as Open-Box, whether it is expired, badges, verified time, picture and write-up. The price already counts the coupon. Also returns the number of offers, the filters of this search with their counts, and next_cursor. A query with no match returns items empty. The site has no delivery place to choose: deals are for the United States.

### How do I automatically search dealnews deals on dealnews.com?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/search-products

### Is there a dealnews.com API to search dealnews deals?

You do not need one. "Search dealnews deals" drives the real dealnews.com pages in a browser, so it works whether or not dealnews.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, refinement.

### What does it return?

It returns url, items, query, next_cursor, refinements, total_results.

### Do I need to be logged in to dealnews.com?

No. It only uses pages of dealnews.com that are reachable without signing in.

### Does it change anything on dealnews.com, or only read data?

It only reads. It looks things up on dealnews.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealnews.com/search-products
