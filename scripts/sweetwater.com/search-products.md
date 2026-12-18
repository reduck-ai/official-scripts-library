# Search Sweetwater products

Automatically search Sweetwater products on sweetwater.com. Search Sweetwater (sweetwater.com, US) by free text. Returns one page of 42 results as Sweetwater shows them: each product's name, link, item id, price in US dollars, price before a discount, deal label, rating and review count, picture, stock flag and open-box offers, with the total count and whether a next page exists. When Sweetwater answers a query with a category page (for example "fender stratocaster"), the run reads that page instead and gives its address in redirected_to.

- Site: sweetwater.com
- Address: `reduck/sweetwater.com/search-products`
- Updated: 2026-12-17 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sweetwater.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 42 results a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, optional): The category page Sweetwater opened instead of search results, or null.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Sweetwater products" do?

Search Sweetwater (sweetwater.com, US) by free text. Returns one page of 42 results as Sweetwater shows them: each product's name, link, item id, price in US dollars, price before a discount, deal label, rating and review count, picture, stock flag and open-box offers, with the total count and whether a next page exists. When Sweetwater answers a query with a category page (for example "fender stratocaster"), the run reads that page instead and gives its address in redirected_to.

### How do I automatically search Sweetwater products on sweetwater.com?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/search-products

### Is there a sweetwater.com API to search Sweetwater products?

You do not need one. "Search Sweetwater products" drives the real sweetwater.com pages in a browser, so it works whether or not sweetwater.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, redirected_to, total_results.

### Do I need to be logged in to sweetwater.com?

No. It only uses pages of sweetwater.com that are reachable without signing in.

### Does it change anything on sweetwater.com, or only read data?

It only reads. It looks things up on sweetwater.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sweetwater.com/search-products
