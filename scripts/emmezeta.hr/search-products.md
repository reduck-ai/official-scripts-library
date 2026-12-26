# Search Emmezeta products

Automatically search Emmezeta products on emmezeta.hr. Search the Emmezeta (emmezeta.hr) webshop by free text, with its sort and the filters of its left column. Returns one page of 36 results with each product's code, link, name, price in euros, the struck price of a clearance, the Klub member price and its conditions, the earlier reference price, pictures and badges, plus total_count, has_next_page and the filters with their values for the same search. The site does not show ratings or reviews. Its search is fuzzy, so a query with no real match can still return a few products.

- Site: emmezeta.hr
- Address: `reduck/emmezeta.hr/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emmezeta.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box (Croatian, e.g. "madrac").
- `page` (integer, optional): Result page, 36 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: position (the site's default), name, or price.
- `filters` (object, optional): Filters of the left column, as {attribute_code: [values]}, e.g. {"boja": ["Bijela"]}. Codes and values come from filters in a previous result for the same query.
- `sort_direction` (string, optional): Direction of sort.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)
- `sort_options` (array, optional)

## FAQ

### What does "Search Emmezeta products" do?

Search the Emmezeta (emmezeta.hr) webshop by free text, with its sort and the filters of its left column. Returns one page of 36 results with each product's code, link, name, price in euros, the struck price of a clearance, the Klub member price and its conditions, the earlier reference price, pictures and badges, plus total_count, has_next_page and the filters with their values for the same search. The site does not show ratings or reviews. Its search is fuzzy, so a query with no real match can still return a few products.

### How do I automatically search Emmezeta products on emmezeta.hr?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/search-products

### Is there a emmezeta.hr API to search Emmezeta products?

You do not need one. "Search Emmezeta products" drives the real emmezeta.hr pages in a browser, so it works whether or not emmezeta.hr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, sort_direction.

### What does it return?

It returns page, items, query, filters, currency, total_count, sort_options, has_next_page.

### Do I need to be logged in to emmezeta.hr?

No. It only uses pages of emmezeta.hr that are reachable without signing in.

### Does it change anything on emmezeta.hr, or only read data?

It only reads. It looks things up on emmezeta.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emmezeta.hr/search-products
