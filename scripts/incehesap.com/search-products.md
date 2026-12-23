# Search incehesap.com products

Automatically search incehesap.com products on incehesap.com. Search incehesap.com, the Turkish electronics shop, by free text, with its sort order and paging. Returns one page of results (about 18 a page) with each product's id, name, URL, price in Turkish lira, picture, labels (for example "Günün Fırsatı"), rating, review count and whether it is in stock, and whether a next page exists. A query that names a category or a brand opens that category or brand page on the site, and its products are returned, with the page's URL. A query that matches nothing returns an empty list.

- Site: incehesap.com
- Address: `reduck/incehesap.com/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/incehesap.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/incehesap.com/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: akilli (smart, the default), ucuz (lowest price), pahali (highest price), satilan (best sellers), gezilen (most viewed), yeni (newest).

## Output

- `url` (string, required): The page read: a search, or the category or brand page the site sent the query to.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search incehesap.com products" do?

Search incehesap.com, the Turkish electronics shop, by free text, with its sort order and paging. Returns one page of results (about 18 a page) with each product's id, name, URL, price in Turkish lira, picture, labels (for example "Günün Fırsatı"), rating, review count and whether it is in stock, and whether a next page exists. A query that names a category or a brand opens that category or brand page on the site, and its products are returned, with the page's URL. A query that matches nothing returns an empty list.

### How do I automatically search incehesap.com products on incehesap.com?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/search-products

### Is there a incehesap.com API to search incehesap.com products?

You do not need one. "Search incehesap.com products" drives the real incehesap.com pages in a browser, so it works whether or not incehesap.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to incehesap.com?

No. It only uses pages of incehesap.com that are reachable without signing in.

### Does it change anything on incehesap.com, or only read data?

It only reads. It looks things up on incehesap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/incehesap.com/search-products
