# Search Dunelm products

Automatically search Dunelm products on dunelm.com. Search dunelm.com (UK) by free text, with Dunelm's sort and the filters of its left column (discount, size, colour, brand, price band…), one page of up to 60 results at a time. Each item gives its id, link, name, price and the price before a discount (the lowest of its sizes when they differ, with the range as the card writes it, such as "£14 - £21"), currency GBP, the card's badge ("30% Off", "Special Buy"), pictures, colours, rating and review count. The result also gives the total count, the number of pages, the spelling Dunelm corrected the query to, and the filters the search offers, whose values go back in filters. A query with no match returns an empty list.

- Site: dunelm.com
- Address: `reduck/dunelm.com/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dunelm.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dunelm.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. total_pages says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant, the default), newest, price_desc (Price: High - Low), price_asc (Price: Low - High).
- `filters` (array, optional): Filters as group:value, from filters of an earlier run of the same query, e.g. "shop-by-discount:up-to-30-off" or "colour:white". Values of one group are alternatives; groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): GBP: every price of this result is in pounds sterling.
- `total_pages` (integer, required)
- `total_results` (integer, required)
- `corrected_query` (string | null, optional): The query Dunelm searched instead, when it corrected the spelling. Null otherwise.

## FAQ

### What does "Search Dunelm products" do?

Search dunelm.com (UK) by free text, with Dunelm's sort and the filters of its left column (discount, size, colour, brand, price band…), one page of up to 60 results at a time. Each item gives its id, link, name, price and the price before a discount (the lowest of its sizes when they differ, with the range as the card writes it, such as "£14 - £21"), currency GBP, the card's badge ("30% Off", "Special Buy"), pictures, colours, rating and review count. The result also gives the total count, the number of pages, the spelling Dunelm corrected the query to, and the filters the search offers, whose values go back in filters. A query with no match returns an empty list.

### How do I automatically search Dunelm products on dunelm.com?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/search-products

### Is there a dunelm.com API to search Dunelm products?

You do not need one. "Search Dunelm products" drives the real dunelm.com pages in a browser, so it works whether or not dunelm.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, currency, total_pages, total_results, corrected_query.

### Do I need to be logged in to dunelm.com?

No. It only uses pages of dunelm.com that are reachable without signing in.

### Does it change anything on dunelm.com, or only read data?

It only reads. It looks things up on dunelm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dunelm.com/search-products
