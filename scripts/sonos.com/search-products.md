# Search Sonos US products

Automatically search Sonos US products on sonos.com. Search the products of Sonos's US store (sonos.com/en-us) by free-text query. Sonos shows every result on one page, with no filter and no sort, so the script returns them in the site's order, up to limit, with the result count the page announces. Each item comes with its id (the product page's slug), name, descriptor, URL, price and price before a discount in USD (with the text the page writes), the badges and saving message of its tile, rating out of 5 (null when the tile shows none, as on most sets), colors and picture. A query with no match returns items empty and total_results 0.

- Site: sonos.com
- Address: `reduck/sonos.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "arc ultra" or "speaker".
- `limit` (integer, optional): Maximum number of results to return, from the first. Sonos shows all results of a search on one page.

## Output

- `url` (string, required): Search page read.
- `items` (array, required): Results in page order, at most limit. Empty when nothing matches.
- `query` (string, required): Query searched.
- `currency` (string, required): ISO 4217 code of the prices: USD.
- `total_results` (integer | null, required): Number of results the page announces, null when it shows none.

## FAQ

### What does "Search Sonos US products" do?

Search the products of Sonos's US store (sonos.com/en-us) by free-text query. Sonos shows every result on one page, with no filter and no sort, so the script returns them in the site's order, up to limit, with the result count the page announces. Each item comes with its id (the product page's slug), name, descriptor, URL, price and price before a discount in USD (with the text the page writes), the badges and saving message of its tile, rating out of 5 (null when the tile shows none, as on most sets), colors and picture. A query with no match returns items empty and total_results 0.

### How do I automatically search Sonos US products on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/search-products

### Is there a sonos.com API to search Sonos US products?

You do not need one. "Search Sonos US products" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It only reads. It looks things up on sonos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/search-products
