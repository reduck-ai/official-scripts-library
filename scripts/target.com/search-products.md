# Search Target.com products

Automatically search Target.com products on target.com. Search Target.com by free-text query and return one page of results (about 24 to 30 products, sponsored ones flagged): total result and page counts, has_next_page, and for each product its id (tcin), title, brand, link, current price and regular price in dollars, rating, review count, image, availability and whether it is sponsored. Pass page to read further; has_next_page is false on the last page, and a page past the last returns an empty list. An optional zipCode (5-digit US ZIP) asks for prices and availability for that area instead of the browser's own. Target can answer a query it does not match with popular products instead of an empty list: the results are what Target shows for the query. Pass a tcin or link to Get Target.com product.

- Site: target.com
- Address: `reduck/target.com/search-products`
- Updated: 2026-11-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/target.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/target.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example paper towels.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `zipCode` (string | null, optional): Optional 5-digit US ZIP code to see prices and availability for that area. Omit to use the browser's own location.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `zip_used` (string | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Target.com products" do?

Search Target.com by free-text query and return one page of results (about 24 to 30 products, sponsored ones flagged): total result and page counts, has_next_page, and for each product its id (tcin), title, brand, link, current price and regular price in dollars, rating, review count, image, availability and whether it is sponsored. Pass page to read further; has_next_page is false on the last page, and a page past the last returns an empty list. An optional zipCode (5-digit US ZIP) asks for prices and availability for that area instead of the browser's own. Target can answer a query it does not match with popular products instead of an empty list: the results are what Target shows for the query. Pass a tcin or link to Get Target.com product.

### How do I automatically search Target.com products on target.com?

Ask an AI agent connected to Reduck to run reduck/target.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/search-products

### Is there a target.com API to search Target.com products?

You do not need one. "Search Target.com products" drives the real target.com pages in a browser, so it works whether or not target.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns page, items, query, zip_used, total_pages, has_next_page, total_results.

### Do I need to be logged in to target.com?

No. It only uses pages of target.com that are reachable without signing in.

### Does it change anything on target.com, or only read data?

It only reads. It looks things up on target.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/target.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/target.com/search-products
