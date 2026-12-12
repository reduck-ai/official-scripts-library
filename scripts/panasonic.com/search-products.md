# Search Panasonic products

Automatically search Panasonic products on panasonic.com. Search the products of the Panasonic US store (shop.panasonic.com) by free-text query, with the store's own sort (relevance, price ascending or descending), price range, in-stock filter and the other filters its search page offers for that query (color, features, body zone and so on), which come back in filters with the values to pass. Returns one page of results (24 a page): each item's handle, title, model number (SKU), URL, picture, sale price and regular price in US dollars, discount badge, other badges, promotion labels and rating; limit keeps the first items of the page only. Pass next_page back as page; it is null on the last page and when nothing matches (items is then empty). A filter the page does not offer for the query is refused, not ignored.

- Site: panasonic.com
- Address: `reduck/panasonic.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example shaver.
- `page` (integer, optional): The result page: 1 for the first, then next_page of the previous call.
- `sort` (string, optional): The store's sort: relevance (default), price-ascending or price-descending.
- `limit` (integer, optional): Return at most this many items of the page. Omit for the whole page.
- `filters` (array, optional): Other filters as param=value, taken from filters of an earlier call with the same query, for example filter.v.option.color=Black or filter.p.m.custom.features=5-Blade. Values of one param are alternatives; different params all apply.
- `in_stock` (boolean, optional): True to hide out-of-stock products, as the store's availability filter does.
- `price_max` (number, optional): Maximum price in US dollars.
- `price_min` (number, optional): Minimum price in US dollars.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): The results of the page in page order; empty when nothing matches.
- `query` (string, required)
- `filters` (array, required): The filters the search page offers for this query, by group.
- `next_page` (integer | null, required): The page to ask for next; null on the last page and when nothing matches.
- `currency` (string | null, optional): The currency of every price (USD).
- `page_count` (integer | null, optional): The number of result pages as the pagination shows it; null when there is one page or none.

## FAQ

### What does "Search Panasonic products" do?

Search the products of the Panasonic US store (shop.panasonic.com) by free-text query, with the store's own sort (relevance, price ascending or descending), price range, in-stock filter and the other filters its search page offers for that query (color, features, body zone and so on), which come back in filters with the values to pass. Returns one page of results (24 a page): each item's handle, title, model number (SKU), URL, picture, sale price and regular price in US dollars, discount badge, other badges, promotion labels and rating; limit keeps the first items of the page only. Pass next_page back as page; it is null on the last page and when nothing matches (items is then empty). A filter the page does not offer for the query is refused, not ignored.

### How do I automatically search Panasonic products on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/search-products

### Is there a panasonic.com API to search Panasonic products?

You do not need one. "Search Panasonic products" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, in_stock, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, next_page, page_count.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It only reads. It looks things up on panasonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/search-products
