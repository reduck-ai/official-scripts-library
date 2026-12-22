# Search Dedeman products

Automatically search Dedeman products on dedeman.ro. Search dedeman.ro, the Romanian DIY and home store, by free-text query, with its sort orders (relevance, price ascending or descending, newest, special offers) and pages of 72 results. Returns the total count the site states, whether a next page exists, the currency (RON), and each result's id, URL, name, price, price before a discount and its label (for example "Super Preț"), unit of sale, picture, rating and review count, badges (for example a warranty label), whether it is sponsored, and its availability lines as the card writes them. An empty list when the site says nothing matches.

- Site: dedeman.ro
- Address: `reduck/dedeman.ro/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dedeman.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/search-products
```

## Input

- `query` (string, required): Free-text search query, in Romanian for best results (for example "bormasina").
- `page` (integer, optional): Result page, 72 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: score (relevance, the default), price-asc, price-desc, date (newest), discount (special offers first).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: RON (the site writes lei).
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count of products the page title states.

## FAQ

### What does "Search Dedeman products" do?

Search dedeman.ro, the Romanian DIY and home store, by free-text query, with its sort orders (relevance, price ascending or descending, newest, special offers) and pages of 72 results. Returns the total count the site states, whether a next page exists, the currency (RON), and each result's id, URL, name, price, price before a discount and its label (for example "Super Preț"), unit of sale, picture, rating and review count, badges (for example a warranty label), whether it is sponsored, and its availability lines as the card writes them. An empty list when the site says nothing matches.

### How do I automatically search Dedeman products on dedeman.ro?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/search-products

### Is there a dedeman.ro API to search Dedeman products?

You do not need one. "Search Dedeman products" drives the real dedeman.ro pages in a browser, so it works whether or not dedeman.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to dedeman.ro?

No. It only uses pages of dedeman.ro that are reachable without signing in.

### Does it change anything on dedeman.ro, or only read data?

It only reads. It looks things up on dedeman.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dedeman.ro/search-products
