# Search AJIO products

Automatically search AJIO products on ajio.com. Search AJIO products by keywords and get names, brands, prices in Indian rupees and discounts, one page at a time.

- Site: ajio.com
- Address: `reduck/ajio.com/search-products`
- Updated: 2026-12-18 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find products to compare or to read in detail with the Get AJIO product script. Results come in the store's order of relevance, with the total number of results and pages. A search with no match, or a page after the last one, gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/search-products
```

## Input

- `page` (integer, required): The page of results, 45 products a page, starting at 1.
- `query` (string, required): The keywords, as typed in AJIO's search box (e.g. linen shirt).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search AJIO products" do?

Search AJIO (ajio.com, India) by keywords, one page at a time in the store's order of relevance: for each product its code (pass it to Get AJIO product), name, brand, link, price and price before discount in Indian rupees, discount, category, image, and its rating and rating count when the card shows them, plus the total number of results and pages. A search card shows no stock, delivery or condition: those fields are null. A search with no match, or a page after the last, gives an empty list. When AJIO refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search AJIO products on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/search-products

### Is there a ajio.com API to search AJIO products?

You do not need one. "Search AJIO products" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Required: query, page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It only reads. It looks things up on ajio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/search-products
