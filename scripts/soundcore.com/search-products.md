# Search soundcore US products

Automatically search soundcore US products on soundcore.com. Search the products of the soundcore US store (soundcore.com) by free-text query, with the sorts the site offers (relevance, price low to high, price high to low). Returns one page of results as the site pages them (12 a page): each product's name, URL, Shopify handle, price and price before a discount as the card shows them, the card's line when it shows no price, its discount badge (for example "$50 OFF"), whether its buy button is enabled, and its image; plus the number of products found (the count the page shows when it has loaded it, else the search service's total), the page count and has_next_page. A product the search answers but the page does not draw is left out, as on the page. The site's search is broad: it returns related products for most queries. The price sorts follow the site's own order, which ranks by the regular price. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 12 results a page. has_next_page says when to stop.
- `sort` (string, optional): relevance (the site's default), price_asc (price low to high) or price_desc (price high to low).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in the site's order.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the prices: USD.
- `has_next_page` (boolean, required): True when the site has a next page of results.
- `sort` (string, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional): The number of products the search page says it found.

## FAQ

### What does "Search soundcore US products" do?

Search the products of the soundcore US store (soundcore.com) by free-text query, with the sorts the site offers (relevance, price low to high, price high to low). Returns one page of results as the site pages them (12 a page): each product's name, URL, Shopify handle, price and price before a discount as the card shows them, the card's line when it shows no price, its discount badge (for example "$50 OFF"), whether its buy button is enabled, and its image; plus the number of products found (the count the page shows when it has loaded it, else the search service's total), the page count and has_next_page. A product the search answers but the page does not draw is left out, as on the page. The site's search is broad: it returns related products for most queries. The price sorts follow the site's own order, which ranks by the regular price. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

### How do I automatically search soundcore US products on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/search-products

### Is there a soundcore.com API to search soundcore US products?

You do not need one. "Search soundcore US products" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It only reads. It looks things up on soundcore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/search-products
