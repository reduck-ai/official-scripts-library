# Search Marks & Spencer products

Automatically search Marks & Spencer products on marksandspencer.com. Search the UK store of Marks & Spencer (marksandspencer.com) by free text, with the site's sort orders, one page of 48 results at a time. Each result gives its product code, URL, name, brand, price in pounds (the lowest of a range, with the highest beside it), the price before a reduction, picture, rating and review count, colours, badges and whether it is sold online only. Returns the total count, the sort options and has_next_page. A search the site sends to a category page returns that page's products. When nothing matches, items is empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: marksandspencer.com
- Address: `reduck/marksandspencer.com/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/marksandspencer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "jumper" or a product code.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: default (relevance), daysSinceLaunch desc (new arrivals), best_seller desc (best selling), minPrice asc (price low to high), maxPrice desc (price high to low), averageRating desc (ratings).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `currency` (string | null, optional)
- `sort_options` (array, optional)

## FAQ

### What does "Search Marks & Spencer products" do?

Search the UK store of Marks & Spencer (marksandspencer.com) by free text, with the site's sort orders, one page of 48 results at a time. Each result gives its product code, URL, name, brand, price in pounds (the lowest of a range, with the highest beside it), the price before a reduction, picture, rating and review count, colours, badges and whether it is sold online only. Returns the total count, the sort options and has_next_page. A search the site sends to a category page returns that page's products. When nothing matches, items is empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Marks & Spencer products on marksandspencer.com?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/search-products

### Is there a marksandspencer.com API to search Marks & Spencer products?

You do not need one. "Search Marks & Spencer products" drives the real marksandspencer.com pages in a browser, so it works whether or not marksandspencer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency, sort_options, has_next_page.

### Do I need to be logged in to marksandspencer.com?

No. It only uses pages of marksandspencer.com that are reachable without signing in.

### Does it change anything on marksandspencer.com, or only read data?

It only reads. It looks things up on marksandspencer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/marksandspencer.com/search-products
