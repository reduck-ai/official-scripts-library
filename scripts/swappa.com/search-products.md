# Search Swappa products

Automatically search Swappa products on swappa.com. Search the products of Swappa, the US marketplace of used and refurbished tech, by free-text query. Returns one page of up to 60 products: each product (a model, or a model on one carrier) with its id, carrier, title, URL, image and the lowest price of its listings for sale now, in USD (price is null when no listing is for sale). Also returns the number of matching products and has_next_page; pass page for the next page. The search page offers no filter and no sort. A query that matches nothing returns an empty items list and total_results 0.

- Site: swappa.com
- Address: `reduck/swappa.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/swappa.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/swappa.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "iphone 15" or "macbook air m2".
- `page` (integer, optional): Result page (60 products a page). has_next_page says when to stop.

## Output

- `url` (string, required): The search page that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): Currency code of the prices: USD.
- `has_next_page` (boolean, required): True when a next page of results exists.
- `total_results` (integer | null, required): Number of products the search matches, on all pages, as the page states it.

## FAQ

### What does "Search Swappa products" do?

Search the products of Swappa, the US marketplace of used and refurbished tech, by free-text query. Returns one page of up to 60 products: each product (a model, or a model on one carrier) with its id, carrier, title, URL, image and the lowest price of its listings for sale now, in USD (price is null when no listing is for sale). Also returns the number of matching products and has_next_page; pass page for the next page. The search page offers no filter and no sort. A query that matches nothing returns an empty items list and total_results 0.

### How do I automatically search Swappa products on swappa.com?

Ask an AI agent connected to Reduck to run reduck/swappa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/search-products

### Is there a swappa.com API to search Swappa products?

You do not need one. "Search Swappa products" drives the real swappa.com pages in a browser, so it works whether or not swappa.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to swappa.com?

No. It only uses pages of swappa.com that are reachable without signing in.

### Does it change anything on swappa.com, or only read data?

It only reads. It looks things up on swappa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/swappa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/swappa.com/search-products
