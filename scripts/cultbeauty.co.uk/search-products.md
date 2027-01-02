# Search Cult Beauty UK products

Automatically search Cult Beauty UK products on cultbeauty.co.uk. Search cultbeauty.co.uk for beauty products by keyword, one page of results at a time, with the sort the site offers. Each product has its id, URL, name, brand, price and the recommended retail price it is reduced from, in GBP, picture, rating and review count, its offer badge and sizes. Cult Beauty often answers a search with a category or brand page; the products of that page are returned and its address is in url. A search with no match returns an empty list. Pass next_page back as page for more.

- Site: cultbeauty.co.uk
- Address: `reduck/cultbeauty.co.uk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultbeauty.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/search-products
```

## Input

- `query` (string, required): Words to search for, such as a product, a brand or an ingredient.
- `page` (integer, optional): The page of results, from next_page of an earlier call.
- `sort` (string, optional): The order of the results, as the site's sort menu offers it. Omit for the site's default (popularity).

## Output

- `url` (string, required)
- `items` (array, required)
- `next_page` (integer | null, required)
- `title` (string | null, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Cult Beauty UK products" do?

Search cultbeauty.co.uk for beauty products by keyword, one page of results at a time, with the sort the site offers. Each product has its id, URL, name, brand, price and the recommended retail price it is reduced from, in GBP, picture, rating and review count, its offer badge and sizes. Cult Beauty often answers a search with a category or brand page; the products of that page are returned and its address is in url. A search with no match returns an empty list. Pass next_page back as page for more.

### How do I automatically search Cult Beauty UK products on cultbeauty.co.uk?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/search-products

### Is there a cultbeauty.co.uk API to search Cult Beauty UK products?

You do not need one. "Search Cult Beauty UK products" drives the real cultbeauty.co.uk pages in a browser, so it works whether or not cultbeauty.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, items, title, currency, next_page, total_results.

### Do I need to be logged in to cultbeauty.co.uk?

No. It only uses pages of cultbeauty.co.uk that are reachable without signing in.

### Does it change anything on cultbeauty.co.uk, or only read data?

It only reads. It looks things up on cultbeauty.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultbeauty.co.uk/search-products
