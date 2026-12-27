# Search Backcountry products

Automatically search Backcountry products on backcountry.com. Search Backcountry.com (US) by free-text query, one page of results at a time (about 42 a page), in a sort order the site offers. Each result gives its id, URL, name, brand, price range in US dollars, regular price and "up to % off" when some variants are on sale, promotion label, pictures and colours, stock, rating and review count. has_next_page is false on the last page. A query with no match returns an empty list. Backcountry serves the US only: it sends a browser from outside the US to a page with no search, and the run then fails and says so. On a Reduck cloud browser, set country US.

- Site: backcountry.com
- Address: `reduck/backcountry.com/search-products`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backcountry.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backcountry.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: -relevance (Featured, the default), -rating (Highest Rated), newest (New Arrivals), price (Lowest Price), -price (Highest Price), -discount (Percent Off).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `sort_options` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Backcountry products" do?

Search Backcountry.com (US) by free-text query, one page of results at a time (about 42 a page), in a sort order the site offers. Each result gives its id, URL, name, brand, price range in US dollars, regular price and "up to % off" when some variants are on sale, promotion label, pictures and colours, stock, rating and review count. has_next_page is false on the last page. A query with no match returns an empty list. Backcountry serves the US only: it sends a browser from outside the US to a page with no search, and the run then fails and says so. On a Reduck cloud browser, set country US.

### How do I automatically search Backcountry products on backcountry.com?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/search-products

### Is there a backcountry.com API to search Backcountry products?

You do not need one. "Search Backcountry products" drives the real backcountry.com pages in a browser, so it works whether or not backcountry.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, currency, sort_options, has_next_page, total_results.

### Do I need to be logged in to backcountry.com?

No. It only uses pages of backcountry.com that are reachable without signing in.

### Does it change anything on backcountry.com, or only read data?

It only reads. It looks things up on backcountry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backcountry.com/search-products
