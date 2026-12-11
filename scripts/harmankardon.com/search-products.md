# Search Harman Kardon US products

Automatically search Harman Kardon US products on harmankardon.com. Search Harman Kardon's US store (www.harmankardon.com) by free-text query, with the store's sort orders and its filters. Returns one page of results: the total the store counts, has_next_page, the sort orders the page offers (pass one id back as sort), the filters it offers (name and value to pass back in refinements), and the products in page order up to limit, each with name, product id, variant id, category, URL, price and price before the discount in USD, deal label (e.g. "Save 80%"), badges and picture. Nothing found, or a page past the last one: items empty and has_next_page false. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

- Site: harmankardon.com
- Address: `reduck/harmankardon.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harmankardon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "aura" or "soundbar".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, by its id from sorts (e.g. price-low-to-high). Default: the store's own order.
- `limit` (integer, optional): Maximum number of products to return from the page. Default: all of them.
- `refinements` (array, optional): Filters, each as name:value from the filters of an earlier result, e.g. "color:Black".

## Output

- `url` (string, required): The search page of the query and its filters.
- `page` (integer, required)
- `items` (array, required): Products of the page, in page order, up to limit.
- `query` (string, required)
- `sorts` (array, required): The sort orders the page offers.
- `total` (integer, required): Number of results the store counts. 0 when nothing matches.
- `filters` (array, required): Filters the page links for this search.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Harman Kardon US products" do?

Search Harman Kardon's US store (www.harmankardon.com) by free-text query, with the store's sort orders and its filters. Returns one page of results: the total the store counts, has_next_page, the sort orders the page offers (pass one id back as sort), the filters it offers (name and value to pass back in refinements), and the products in page order up to limit, each with name, product id, variant id, category, URL, price and price before the discount in USD, deal label (e.g. "Save 80%"), badges and picture. Nothing found, or a page past the last one: items empty and has_next_page false. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

### How do I automatically search Harman Kardon US products on harmankardon.com?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/search-products

### Is there a harmankardon.com API to search Harman Kardon US products?

You do not need one. "Search Harman Kardon US products" drives the real harmankardon.com pages in a browser, so it works whether or not harmankardon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements.

### What does it return?

It returns url, page, items, query, sorts, total, filters, has_next_page.

### Do I need to be logged in to harmankardon.com?

No. It only uses pages of harmankardon.com that are reachable without signing in.

### Does it change anything on harmankardon.com, or only read data?

It only reads. It looks things up on harmankardon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harmankardon.com/search-products
