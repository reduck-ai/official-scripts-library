# Search Focus Camera products

Automatically search Focus Camera products on focuscamera.com. Search the products of Focus Camera (focuscamera.com) by free-text query, one results page at a time in the site's order or one of its sorts (relevance, price ascending, price descending), with the filters the search page offers (taken from the filters output: category, brand, availability and others) and a price range in US dollars. Each product has its id, handle and link, title, price and the struck-through price before a discount in US dollars, the stock status and the card's label as the page writes them, and image. Returns the filters the page offers with their counts, the total number of pages and next_page (null on the last page). A query with no match returns an empty list. A filter the page does not offer is refused.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/search-products
```

## Input

- `query` (string, required): The search text.
- `page` (integer, optional): Results page; pass next_page of the previous answer.
- `sort` (string, optional): The page's sort. Omit for relevance.
- `filters` (array, optional): Filters as name=value, taken from the values of the filters output, such as filter.p.vendor=Sony.
- `max_price` (number, optional): Highest price in US dollars.
- `min_price` (number, optional): Lowest price in US dollars.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional): The results page read.
- `filters` (array, optional): The filters the page offers for this search: pass a value in filters.
- `next_page` (integer | null, optional): Pass as page for the next results; null on the last page.
- `total_pages` (integer | null, optional): The last page the pagination offers.

## FAQ

### What does "Search Focus Camera products" do?

Search the products of Focus Camera (focuscamera.com) by free-text query, one results page at a time in the site's order or one of its sorts (relevance, price ascending, price descending), with the filters the search page offers (taken from the filters output: category, brand, availability and others) and a price range in US dollars. Each product has its id, handle and link, title, price and the struck-through price before a discount in US dollars, the stock status and the card's label as the page writes them, and image. Returns the filters the page offers with their counts, the total number of pages and next_page (null on the last page). A query with no match returns an empty list. A filter the page does not offer is refused.

### How do I automatically search Focus Camera products on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/search-products

### Is there a focuscamera.com API to search Focus Camera products?

You do not need one. "Search Focus Camera products" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, next_page, total_pages.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It only reads. It looks things up on focuscamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/search-products
