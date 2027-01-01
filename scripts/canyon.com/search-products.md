# Search Canyon products

Automatically search Canyon products on canyon.com. Search canyon.com (German store, de-de) by free text. Returns one page of results (24 a page) in items, each with its id, name, highlights line, url, price, list_price, savings line, badges, colours, images and the other fields of the product contract, plus the total count the page states and has_next_page. Prices are in euros as the German store shows them. An empty items list means the store says it found nothing.

- Site: canyon.com
- Address: `reduck/canyon.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canyon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canyon.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "ultimate" or "grizl".
- `page` (integer, optional): Result page, 24 products a page.
- `country` (string, optional): Only DE is served by this script (the de-de store). Another country is refused.
- `zipCode` (string, optional): Not used: canyon.com search shows no delivery place and takes no postcode. Accepted for the shop contract.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The product count the page states ("81 Artikel").
- `currency` (string, required): EUR
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Canyon products" do?

Search canyon.com (German store, de-de) by free text. Returns one page of results (24 a page) in items, each with its id, name, highlights line, url, price, list_price, savings line, badges, colours, images and the other fields of the product contract, plus the total count the page states and has_next_page. Prices are in euros as the German store shows them. An empty items list means the store says it found nothing.

### How do I automatically search Canyon products on canyon.com?

Ask an AI agent connected to Reduck to run reduck/canyon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/search-products

### Is there a canyon.com API to search Canyon products?

You do not need one. "Search Canyon products" drives the real canyon.com pages in a browser, so it works whether or not canyon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, zipCode.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to canyon.com?

No. It only uses pages of canyon.com that are reachable without signing in.

### Does it change anything on canyon.com, or only read data?

It only reads. It looks things up on canyon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canyon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canyon.com/search-products
