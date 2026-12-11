# Search Kaufland products

Automatically search Kaufland products on kaufland.de. Search kaufland.de by keyword and get one page of products with price, shipping fee, rating, seller and delivery time.

- Site: kaufland.de
- Address: `reduck/kaufland.de/search-products`
- Updated: 2026-12-10 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find and compare products on Kaufland Germany. Prices and shipping fees are in euros. It also gives the number of results the site shows. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kaufland.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kaufland.de/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in Kaufland's search box (German works best, e.g. "handtuch").
- `page` (integer, optional): Results page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required): True when the page offers a next results page.
- `message` (string | null, optional): What Kaufland says when the search has no result, in its words. Null when there are results.
- `total_results` (integer | null, optional): The result count the site states; it caps large counts (e.g. 10000 for "10.000+"). 0 when the site finds nothing.

## FAQ

### What does "Search Kaufland products" do?

Search kaufland.de by keyword, one results page at a time: each product's id, link, name, price and shipping fee in euros, rating, review count, delivery window and image (seller only when the tile shows one), along with the result count the site states and whether a next page exists. A search Kaufland answers with no result returns an empty list, total 0 and Kaufland's own message.

### How do I automatically search Kaufland products on kaufland.de?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/search-products

### Is there a kaufland.de API to search Kaufland products?

You do not need one. "Search Kaufland products" drives the real kaufland.de pages in a browser, so it works whether or not kaufland.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, message, has_next_page, total_results.

### Do I need to be logged in to kaufland.de?

No. It only uses pages of kaufland.de that are reachable without signing in.

### Does it change anything on kaufland.de, or only read data?

It only reads. It looks things up on kaufland.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kaufland.de/search-products
