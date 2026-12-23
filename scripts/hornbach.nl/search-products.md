# Search HORNBACH Netherlands products

Automatically search HORNBACH Netherlands products on hornbach.nl. Search hornbach.nl by free text, with the site's sort orders, one page of up to 72 results at a time. HORNBACH often answers a search with the category page that matches it (a search for "boormachine" opens the category Boormachines): the results are then that category's products, and category and url say which page it was. Each result has its article number (id) and URL for get-product, name, brand, price in euros with its sales unit, the price per base unit and the price before a discount when the card shows them, picture, rating and review count, the card's online order and pickup lines, seller, badges and variant count. Returns total_results and page_count; a page past the last one, or a search with no match, returns an empty list. A search that HORNBACH sends to a page that is not a list of products (a service page) fails with an error that gives that page.

- Site: hornbach.nl
- Address: `reduck/hornbach.nl/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hornbach.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hornbach.nl/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "accuboormachine".
- `page` (integer, optional): Result page, 72 results a page. page_count says how many there are.
- `sort` (string, optional): Sort order: SCORE (relevance, the default), PRICE_ASC, PRICE_DESC, RATING_DESC (best rated), BRAND_ASC, BRAND_DESC, TITLE_ASC, TITLE_DESC.

## Output

- `url` (string, required): The page the search ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `page_count` (integer | null, required)
- `total_results` (integer | null, required)
- `category` (string | null, optional): The category HORNBACH answered the search with, when it did. Null for a plain search result.

## FAQ

### What does "Search HORNBACH Netherlands products" do?

Search hornbach.nl by free text, with the site's sort orders, one page of up to 72 results at a time. HORNBACH often answers a search with the category page that matches it (a search for "boormachine" opens the category Boormachines): the results are then that category's products, and category and url say which page it was. Each result has its article number (id) and URL for get-product, name, brand, price in euros with its sales unit, the price per base unit and the price before a discount when the card shows them, picture, rating and review count, the card's online order and pickup lines, seller, badges and variant count. Returns total_results and page_count; a page past the last one, or a search with no match, returns an empty list. A search that HORNBACH sends to a page that is not a list of products (a service page) fails with an error that gives that page.

### How do I automatically search HORNBACH Netherlands products on hornbach.nl?

Ask an AI agent connected to Reduck to run reduck/hornbach.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.nl/search-products

### Is there a hornbach.nl API to search HORNBACH Netherlands products?

You do not need one. "Search HORNBACH Netherlands products" drives the real hornbach.nl pages in a browser, so it works whether or not hornbach.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, category, currency, page_count, total_results.

### Do I need to be logged in to hornbach.nl?

No. It only uses pages of hornbach.nl that are reachable without signing in.

### Does it change anything on hornbach.nl, or only read data?

It only reads. It looks things up on hornbach.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hornbach.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hornbach.nl/search-products
