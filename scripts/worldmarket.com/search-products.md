# Search World Market products

Automatically search World Market products on worldmarket.com. Search World Market (worldmarket.com, US) products by keywords, 60 a page: id, name, link, lowest and highest price shown and the price before the sale in US dollars, price label (for example Sale), rating, review count, online stock status, colors and image of each, plus the total count and the number of pages. A search with no match gives an empty list and a zero total, and a page past the last one gives an empty list. When World Market sends the keywords to another page instead of results, redirected_to gives that page.

- Site: worldmarket.com
- Address: `reduck/worldmarket.com/search-products`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/worldmarket.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/search-products
```

## Input

- `query` (string, required): Keywords, for example "floor lamp".
- `page` (integer, optional): Results page, 60 products a page.

## Output

- `page` (integer, required)
- `pages` (integer | null, required): Number of result pages.
- `query` (string, required)
- `total` (integer | null, required): Number of products that match, on all pages.
- `products` (array, required)
- `redirected_to` (string | null, required): The page World Market sent these keywords to, when it is not a search results page.

## FAQ

### What does "Search World Market products" do?

Search World Market (worldmarket.com, US) products by keywords, 60 a page: id, name, link, lowest and highest price shown and the price before the sale in US dollars, price label (for example Sale), rating, review count, online stock status, colors and image of each, plus the total count and the number of pages. A search with no match gives an empty list and a zero total, and a page past the last one gives an empty list. When World Market sends the keywords to another page instead of results, redirected_to gives that page.

### How do I automatically search World Market products on worldmarket.com?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/search-products

### Is there a worldmarket.com API to search World Market products?

You do not need one. "Search World Market products" drives the real worldmarket.com pages in a browser, so it works whether or not worldmarket.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, pages, query, total, products, redirected_to.

### Do I need to be logged in to worldmarket.com?

No. It only uses pages of worldmarket.com that are reachable without signing in.

### Does it change anything on worldmarket.com, or only read data?

It only reads. It looks things up on worldmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/worldmarket.com/search-products
