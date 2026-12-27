# Search Aritzia products

Automatically search Aritzia products on aritzia.com. Search Aritzia (aritzia.com) by free-text query, with the site's own sort orders and filters. Returns one page of 24 products: id, name, url, price, list price, currency, pictures, badge, rating, review count, and each colour with its own price and sizes. A product's price is the lowest of its colours, the first one its card shows; price_max is the highest. country picks the store: Canada (CA, the default, in English or French) or the United States (US). refinements lists the filters the site offers for the search, to pass back as group:value. The site shows no delivery line on a search. When nothing matches, items is empty.

- Site: aritzia.com
- Address: `reduck/aritzia.com/search-products`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aritzia.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aritzia.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site.
- `country` (string, optional): The store to browse, by its country: CA (prices in CAD) or US (prices in USD).
- `language` (string, optional): Language of the store. French exists for CA only.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call, for example "brand:Babaton" or "subDept:Coats". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required): The page the site opened for the search.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `refinements` (array, required): The filters the site offers for this search.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Aritzia products" do?

Search Aritzia (aritzia.com) by free-text query, with the site's own sort orders and filters. Returns one page of 24 products: id, name, url, price, list price, currency, pictures, badge, rating, review count, and each colour with its own price and sizes. A product's price is the lowest of its colours, the first one its card shows; price_max is the highest. country picks the store: Canada (CA, the default, in English or French) or the United States (US). refinements lists the filters the site offers for the search, to pass back as group:value. The site shows no delivery line on a search. When nothing matches, items is empty.

### How do I automatically search Aritzia products on aritzia.com?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/search-products

### Is there a aritzia.com API to search Aritzia products?

You do not need one. "Search Aritzia products" drives the real aritzia.com pages in a browser, so it works whether or not aritzia.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, language, refinements.

### What does it return?

It returns url, page, items, query, total, refinements, has_next_page.

### Do I need to be logged in to aritzia.com?

No. It only uses pages of aritzia.com that are reachable without signing in.

### Does it change anything on aritzia.com, or only read data?

It only reads. It looks things up on aritzia.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aritzia.com/search-products
