# Search Tracfone products

Automatically search Tracfone products on tracfone.com. Search Tracfone.com by free-text query in one tab of its search page: phones (the default), accessories, deals or plans, with the page's Brand filter. Returns one page of up to 20 results with the total count, has_next_page and the filters the page offers for this search (brand values with counts): each result's id, title, URL, description, price and price before the discount when the site gives one (as written and as numbers in USD), promotion, brand, category and image. Pass page for the next results, and a brand value from filters as brand; a brand the search does not offer is refused. A query that matches nothing returns items empty and total_results 0. Prices come from the site's search data: some results carry none, and a price the site writes malformed is kept as price_text with price null.

- Site: tracfone.com
- Address: `reduck/tracfone.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `brand` (string, optional): The Brand filter of the search page, as a value from filters (id c_brand) of an earlier search with the same query and tab, for example TCL.
- `category` (string, optional): The tab of the search page to read: phones, accessories, deals or plans (service plans).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required): The filters the search page offers for this search, with their values and counts. Pass a c_brand value as brand.
- `category` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of results the site states for this query, tab and filter.
- `brand` (string | null, optional)

## FAQ

### What does "Search Tracfone products" do?

Search Tracfone.com by free-text query in one tab of its search page: phones (the default), accessories, deals or plans, with the page's Brand filter. Returns one page of up to 20 results with the total count, has_next_page and the filters the page offers for this search (brand values with counts): each result's id, title, URL, description, price and price before the discount when the site gives one (as written and as numbers in USD), promotion, brand, category and image. Pass page for the next results, and a brand value from filters as brand; a brand the search does not offer is refused. A query that matches nothing returns items empty and total_results 0. Prices come from the site's search data: some results carry none, and a price the site writes malformed is kept as price_text with price null.

### How do I automatically search Tracfone products on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/search-products

### Is there a tracfone.com API to search Tracfone products?

You do not need one. "Search Tracfone products" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, brand, category.

### What does it return?

It returns url, page, brand, items, query, filters, category, has_next_page, total_results.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It only reads. It looks things up on tracfone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/search-products
