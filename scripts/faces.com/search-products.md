# Search FACES products

Automatically search FACES products on faces.com. Search the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) by free text, with the store's sort order and paging. Returns one page of results with each product's name, brand, type, size, price (the "from" price when the product has several sizes), struck-through price, badges (such as 30% OFF or Bestseller), rating, review count and pictures, and the total count of results. The store matches loosely: a query with no close match still returns related products.

- Site: faces.com
- Address: `reduck/faces.com/search-products`
- Updated: 2026-12-18 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/faces.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/faces.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page, as the store's Load More gives them. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (FACES Recommends, the default), price-desc (high to low), price-asc (low to high).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search FACES products" do?

Search the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) by free text, with the store's sort order and paging. Returns one page of results with each product's name, brand, type, size, price (the "from" price when the product has several sizes), struck-through price, badges (such as 30% OFF or Bestseller), rating, review count and pictures, and the total count of results. The store matches loosely: a query with no close match still returns related products.

### How do I automatically search FACES products on faces.com?

Ask an AI agent connected to Reduck to run reduck/faces.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/search-products

### Is there a faces.com API to search FACES products?

You do not need one. "Search FACES products" drives the real faces.com pages in a browser, so it works whether or not faces.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to faces.com?

No. It only uses pages of faces.com that are reachable without signing in.

### Does it change anything on faces.com, or only read data?

It only reads. It looks things up on faces.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/faces.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/faces.com/search-products
