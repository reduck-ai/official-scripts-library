# Search GameStop products

Automatically search GameStop products on gamestop.com. Search GameStop by keyword and get one page of products with prices, ratings and availability.

- Site: gamestop.com
- Address: `reduck/gamestop.com/search-products`
- Updated: 2026-12-12 (v9)
- Author: Reduck AI (reduck)

## About

Use it to compare games, consoles or accessories before you buy. It returns one page of results at a time. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamestop.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamestop.com/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price, as a code: USD (GameStop sells in the US only).
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products GameStop states. Null when the page it opened states none.
- `redirected_to` (string | null, optional): The page that GameStop opens in place of its search results for this query, such as a category ("deals" opens https://www.gamestop.com/deals). items then holds the products that page lists, and is empty when it lists none. Null when GameStop shows its search results, the usual case.

## FAQ

### What does "Search GameStop products" do?

Search GameStop products by keyword and return one page of 20 results, as the tiles of the search page show them: variant id, product id, name, link, picture, price and the price before a sale in USD, rating and review count, and the release date line a pre-order shows (availability). GameStop's search tiles show no buy button and no stock line, so available is always null: call get-product with an id to learn whether a shopper can buy it and how it is delivered. store_available is the store's own flag from the tile data, which the page does not show. For some queries GameStop opens another page in place of its results, such as a category: redirected_to gives its address, and items the products it lists, if any. A page past the last one, or a search with no match, returns no items.

### How do I automatically search GameStop products on gamestop.com?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/search-products

### Is there a gamestop.com API to search GameStop products?

You do not need one. "Search GameStop products" drives the real gamestop.com pages in a browser, so it works whether or not gamestop.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_pages, has_next_page, redirected_to, total_results.

### Do I need to be logged in to gamestop.com?

No. It only uses pages of gamestop.com that are reachable without signing in.

### Does it change anything on gamestop.com, or only read data?

It only reads. It looks things up on gamestop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamestop.com/search-products
