# Search Barnes & Noble products

Automatically search Barnes & Noble products on barnesandnoble.com. Search the Barnes & Noble (barnesandnoble.com, US) catalogue by free text, with the sort and the filters of its search page (availability, department, subject, format, age, price range, language). Returns the total number of results, up to limit distinct items (EAN and URL that get-product takes, name, contributors, format, price in USD, price before discount, badges, images) and the filter values the page offers for the search. The search cards show no stock, rating or delivery: those fields are null, and get-product gives them. A browser the site refuses gets an error with cause blocked: retry from another browser.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/search-products
```

## Input

- `query` (string, required): Free-text search: a title, an author, an ISBN or keywords.
- `sort` (string, optional): Sort order: relevance (Top Matches, the default), bestsellers, newest, oldest (publication date), price_asc, price_desc, title (A to Z).
- `limit` (integer, optional): The most items to return. The page shows 24 and loads 24 more each time.
- `filters` (object, optional): The filters of the search page. Values of one filter are alternatives; different filters all apply. The output filters gives the values the page offers for the same query.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filter values the page offers for this search, by the key of the input filters.
- `total` (number | null, optional): The number of items the site finds for the search.

## FAQ

### What does "Search Barnes & Noble products" do?

Search the Barnes & Noble (barnesandnoble.com, US) catalogue by free text, with the sort and the filters of its search page (availability, department, subject, format, age, price range, language). Returns the total number of results, up to limit distinct items (EAN and URL that get-product takes, name, contributors, format, price in USD, price before discount, badges, images) and the filter values the page offers for the search. The search cards show no stock, rating or delivery: those fields are null, and get-product gives them. A browser the site refuses gets an error with cause blocked: retry from another browser.

### How do I automatically search Barnes & Noble products on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/search-products

### Is there a barnesandnoble.com API to search Barnes & Noble products?

You do not need one. "Search Barnes & Noble products" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, filters.

### What does it return?

It returns url, items, query, total, filters.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/search-products
