# Search Bed Bath & Beyond NZ products

Automatically search Bed Bath & Beyond NZ products on bedbathandbeyond.co.nz. Search the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz) by free text, with the store's own sort orders, price range and filters (size, colour, brand, fabric) and its pages of 32 results. Returns total_results, has_next_page, items (product id, name, URL, price in New Zealand dollars, price before the discount, picture, colours, badges such as 60% OFF, CLEARANCE or SOLD OUT) and the refinements this search offers, whose name and value make a filter. When sizes have several prices, price is the lowest and price_max the highest. When the store opens another page for some words, the items are the products of that page and redirected_to gives its address. items is empty when the store finds nothing, or after the last page. A result shows no rating, delivery line or condition: Get Bed Bath & Beyond NZ product gives them. The store ships within New Zealand only.

- Site: bedbathandbeyond.co.nz
- Address: `reduck/bedbathandbeyond.co.nz/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bedbathandbeyond.co.nz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page of the store, 32 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Omit for relevance.
- `limit` (integer, optional): Return at most this number of products of the page, from its first.
- `filters` (array, optional): Filters as name=value, taken from refinements of an earlier call for the same query, for example filter.p.vendor=Avalon. Values of one name are alternatives; different names all apply.
- `maxPrice` (number, optional): Maximum price, in New Zealand dollars.
- `minPrice` (number, optional): Minimum price, in New Zealand dollars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The page the store opens for this query instead of results. Null for a search with results of its own.
- `total_results` (integer | null, required): Null after the last page, where the store gives no count.

## FAQ

### What does "Search Bed Bath & Beyond NZ products" do?

Search the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz) by free text, with the store's own sort orders, price range and filters (size, colour, brand, fabric) and its pages of 32 results. Returns total_results, has_next_page, items (product id, name, URL, price in New Zealand dollars, price before the discount, picture, colours, badges such as 60% OFF, CLEARANCE or SOLD OUT) and the refinements this search offers, whose name and value make a filter. When sizes have several prices, price is the lowest and price_max the highest. When the store opens another page for some words, the items are the products of that page and redirected_to gives its address. items is empty when the store finds nothing, or after the last page. A result shows no rating, delivery line or condition: Get Bed Bath & Beyond NZ product gives them. The store ships within New Zealand only.

### How do I automatically search Bed Bath & Beyond NZ products on bedbathandbeyond.co.nz?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/search-products

### Is there a bedbathandbeyond.co.nz API to search Bed Bath & Beyond NZ products?

You do not need one. "Search Bed Bath & Beyond NZ products" drives the real bedbathandbeyond.co.nz pages in a browser, so it works whether or not bedbathandbeyond.co.nz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, redirected_to, total_results.

### Do I need to be logged in to bedbathandbeyond.co.nz?

No. It only uses pages of bedbathandbeyond.co.nz that are reachable without signing in.

### Does it change anything on bedbathandbeyond.co.nz, or only read data?

It only reads. It looks things up on bedbathandbeyond.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bedbathandbeyond.co.nz/search-products
