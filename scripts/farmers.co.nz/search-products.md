# Search Farmers products

Automatically search Farmers products on farmers.co.nz. Search the New Zealand department store Farmers (farmers.co.nz) by free text, with the store's own sort orders and filters (category, brand, function, price band, colour, size, special offer, stock status). Returns one page of results: total_results, has_next_page, items (product number, name, URL, price in New Zealand dollars, price before the discount, picture, brand, colours, stock status, badges) and the refinements this search offers, whose group and value make a filter. For some words, such as a brand, Farmers opens a brand or category page instead of results: the items are then the products of that page, and redirected_to gives its address. A page with no products of its own, such as gift cards, is refused with the cause no_products. Farmers shows close matches when nothing fits a query exactly. A result shows no delivery line, rating or condition, so these are null: Get Farmers product gives the delivery line. Farmers delivers only within New Zealand.

- Site: farmers.co.nz
- Address: `reduck/farmers.co.nz/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmers.co.nz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/search-products
```

## Input

- `query` (string, required): Free-text search query, or a product number.
- `page` (integer, optional): Result page, in pages of limit products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance-desc (most relevant), arrivaldate-desc (newest arrivals), name-asc, name-desc, productsalepricegross-asc (lowest price first), productsalepricegross-desc (highest price first). Omit for the store's default order.
- `limit` (integer, optional): Products per page. The store's own page holds 24.
- `filters` (array, optional): Filters as group:value, taken from refinements of an earlier call for the same query, for example manufacturername:Breville or productsalepricegross:25-50. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required): The page of the store that shows these results.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price.
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The brand, category or product page that Farmers opens for this query instead of results. Null for a search with results of its own.
- `total_results` (integer | null, required)

## FAQ

### What does "Search Farmers products" do?

Search the New Zealand department store Farmers (farmers.co.nz) by free text, with the store's own sort orders and filters (category, brand, function, price band, colour, size, special offer, stock status). Returns one page of results: total_results, has_next_page, items (product number, name, URL, price in New Zealand dollars, price before the discount, picture, brand, colours, stock status, badges) and the refinements this search offers, whose group and value make a filter. For some words, such as a brand, Farmers opens a brand or category page instead of results: the items are then the products of that page, and redirected_to gives its address. A page with no products of its own, such as gift cards, is refused with the cause no_products. Farmers shows close matches when nothing fits a query exactly. A result shows no delivery line, rating or condition, so these are null: Get Farmers product gives the delivery line. Farmers delivers only within New Zealand.

### How do I automatically search Farmers products on farmers.co.nz?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/search-products

### Is there a farmers.co.nz API to search Farmers products?

You do not need one. "Search Farmers products" drives the real farmers.co.nz pages in a browser, so it works whether or not farmers.co.nz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, redirected_to, total_results.

### Do I need to be logged in to farmers.co.nz?

No. It only uses pages of farmers.co.nz that are reachable without signing in.

### Does it change anything on farmers.co.nz, or only read data?

It only reads. It looks things up on farmers.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmers.co.nz/search-products
