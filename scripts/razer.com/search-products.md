# Search Razer US store products

Automatically search Razer US store products on razer.com. Search the products of the Razer US store (razer.com) by free-text query, with the store's sort orders (relevance, newest, price low to high, price high to low) and the filters of its left column (category, collections such as Deals or Bundles, colour, connectivity, availability and the product attributes), whose values each result lists in filters with their counts. Returns one page of 18 results: items with part number, name, URL, image, price and the price before a discount in USD, the saving, the badge, stock status and summary, plus total_results, page and has_next_page. A query with no match returns items empty and has_next_page false.

- Site: razer.com
- Address: `reduck/razer.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 18 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the store: relevance (the default), newest, price_asc (low to high), price_desc (high to low).
- `refinements` (array, optional): Filters of the store's left column, each as group:value, e.g. "CATEGORY_en_us:Mice" or "_collections:Deals". Take them from filters of an earlier result for the same query. Values of one group are alternatives; different groups all apply.

## Output

- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required): The filter groups of the left column for this search, with each value and its count. Pass group:value back in refinements.
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Number of products that match the query and filters.
- `url` (string, optional)

## FAQ

### What does "Search Razer US store products" do?

Search the products of the Razer US store (razer.com) by free-text query, with the store's sort orders (relevance, newest, price low to high, price high to low) and the filters of its left column (category, collections such as Deals or Bundles, colour, connectivity, availability and the product attributes), whose values each result lists in filters with their counts. Returns one page of 18 results: items with part number, name, URL, image, price and the price before a discount in USD, the saving, the badge, stock status and summary, plus total_results, page and has_next_page. A query with no match returns items empty and has_next_page false.

### How do I automatically search Razer US store products on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/search-products

### Is there a razer.com API to search Razer US store products?

You do not need one. "Search Razer US store products" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refinements.

### What does it return?

It returns url, page, sort, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It only reads. It looks things up on razer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/search-products
