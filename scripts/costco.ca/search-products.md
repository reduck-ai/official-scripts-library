# Search Costco.ca products

Automatically search Costco.ca products on costco.ca. Search the products of Costco Canada (costco.ca) by keyword, 24 per page, with the site's sort. Each product gives its link and id (which get-product takes), name, price in Canadian dollars as the tile shows it (the lowest of a range), the was price and the instant-saving line when there is one, whether it is members-only, its badges, picture, rating, review count and its delivery and warehouse lines. A search that the site answers with a category page returns that page's products. A search with no match returns an empty list. costco.ca refuses the addresses of some countries (seen from Turkey; Canada and the US work): from those the run fails with an error that says so.

- Site: costco.ca
- Address: `reduck/costco.ca/search-products`
- Updated: 2026-12-30 (v8)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.ca/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "coffee maker".
- `page` (integer, optional): Page of 24 results, starting at 1.
- `sort` (string, optional)
- `zipCode` (string, optional): A Canadian postal code to deliver to, e.g. V6B 1A1. Without it, the site's default place.

## Output

- `items` (array, required)
- `url` (string, optional): The page the browser ended on: a search, or the category page the site sent the search to.
- `page` (integer, optional)
- `query` (string, optional)
- `heading` (string | null, optional): The count line the page shows, e.g. 25 - 48 of 118 results for "paper towels".
- `currency` (string | null, optional)

## FAQ

### What does "Search Costco.ca products" do?

Search the products of Costco Canada (costco.ca) by keyword, 24 per page, with the site's sort. Each product gives its link and id (which get-product takes), name, price in Canadian dollars as the tile shows it (the lowest of a range), the was price and the instant-saving line when there is one, whether it is members-only, its badges, picture, rating, review count and its delivery and warehouse lines. A search that the site answers with a category page returns that page's products. A search with no match returns an empty list. costco.ca refuses the addresses of some countries (seen from Turkey; Canada and the US work): from those the run fails with an error that says so.

### How do I automatically search Costco.ca products on costco.ca?

Ask an AI agent connected to Reduck to run reduck/costco.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/search-products

### Is there a costco.ca API to search Costco.ca products?

You do not need one. "Search Costco.ca products" drives the real costco.ca pages in a browser, so it works whether or not costco.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, heading, currency.

### Do I need to be logged in to costco.ca?

No. It only uses pages of costco.ca that are reachable without signing in.

### Does it change anything on costco.ca, or only read data?

It only reads. It looks things up on costco.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.ca/search-products
