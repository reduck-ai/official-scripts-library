# Search Kiabi products

Automatically search Kiabi products on kiabi.com. Search the Kiabi France shop (kiabi.com, prices in euros) by free text, with the site's own sort orders. Returns one page of 40 products: the total number of results, the page count and has_next_page, then for each product its product id (one color), link, title, brand, color, price and list price, discount, rating, review count, image, seller (Kiabi or a partner seller), whether it can be bought online and its sizes, each with the sku to pass to Add Kiabi product to cart. The site shows at most 25 pages. Stop paging when has_next_page is false. A search with no match returns an empty list. Pass a link to Get Kiabi product.

- Site: kiabi.com
- Address: `reduck/kiabi.com/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kiabi.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kiabi.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example "pull".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, newest, best rated, biggest discount.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price of this page (EUR).
- `total_pages` (integer | null, required): Kiabi shows at most 25 pages.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Kiabi products" do?

Search the Kiabi France shop (kiabi.com, prices in euros) by free text, with the site's own sort orders. Returns one page of 40 products: the total number of results, the page count and has_next_page, then for each product its product id (one color), link, title, brand, color, price and list price, discount, rating, review count, image, seller (Kiabi or a partner seller), whether it can be bought online and its sizes, each with the sku to pass to Add Kiabi product to cart. The site shows at most 25 pages. Stop paging when has_next_page is false. A search with no match returns an empty list. Pass a link to Get Kiabi product.

### How do I automatically search Kiabi products on kiabi.com?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/search-products

### Is there a kiabi.com API to search Kiabi products?

You do not need one. "Search Kiabi products" drives the real kiabi.com pages in a browser, so it works whether or not kiabi.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to kiabi.com?

No. It only uses pages of kiabi.com that are reachable without signing in.

### Does it change anything on kiabi.com, or only read data?

It only reads. It looks things up on kiabi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kiabi.com/search-products
