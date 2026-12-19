# Search Chewy products

Automatically search Chewy products on chewy.com. Search Chewy (chewy.com) by free-text query, one page of about 36 products at a time. Each result gives its id (which Get a Chewy product takes), name, URL, brand, pictures, price, the struck-through list price when the card shows one, the Autoship price, price per unit, rating, review count, the card's delivery and deal lines, its flag (Deal, New), the choice of variants it names (6 Sizes) and whether it is sponsored. For many common searches Chewy answers with a category page: url then gives that page and the results are its products. Returns the total count; has_next_page says when to stop. Prices are in US dollars. When Chewy refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: chewy.com
- Address: `reduck/chewy.com/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chewy.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chewy.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 36 products a page. has_next_page says when to stop.

## Output

- `url` (string, required): The page Chewy answered with: a search, or a category page when Chewy sends the search there.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Chewy products" do?

Search Chewy (chewy.com) by free-text query, one page of about 36 products at a time. Each result gives its id (which Get a Chewy product takes), name, URL, brand, pictures, price, the struck-through list price when the card shows one, the Autoship price, price per unit, rating, review count, the card's delivery and deal lines, its flag (Deal, New), the choice of variants it names (6 Sizes) and whether it is sponsored. For many common searches Chewy answers with a category page: url then gives that page and the results are its products. Returns the total count; has_next_page says when to stop. Prices are in US dollars. When Chewy refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Chewy products on chewy.com?

Ask an AI agent connected to Reduck to run reduck/chewy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/search-products

### Is there a chewy.com API to search Chewy products?

You do not need one. "Search Chewy products" drives the real chewy.com pages in a browser, so it works whether or not chewy.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to chewy.com?

No. It only uses pages of chewy.com that are reachable without signing in.

### Does it change anything on chewy.com, or only read data?

It only reads. It looks things up on chewy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chewy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chewy.com/search-products
