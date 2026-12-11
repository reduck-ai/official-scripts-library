# Search Element Electronics products

Automatically search Element Electronics products on elementelectronics.com. Search the Element Electronics US catalogue (TVs, projectors, monitors, sound bars, appliances) by free-text query, with the site's sort orders, one page of up to 24 results at a time. Returns per product its id, name, model number, URL, picture, stock state and the site's product categories. Element sells through other retailers and shows no price, so price is always null. A query with no match returns an empty list; a page past the last one returns an empty list with has_next_page false.

- Site: elementelectronics.com
- Address: `reduck/elementelectronics.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elementelectronics.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/search-products
```

## Input

- `query` (string, required): Free-text query, for example 4k, sound bar or a model number such as EMQ600AF100G.
- `page` (integer, optional): Result page, from 1 (24 results a page). has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: relevance (its default), popularity, rating, date (latest), price (low to high), price-desc (high to low). Omit for the default.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches or the page is past the last one.
- `query` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional): The sort asked, null for the site's default.

## FAQ

### What does "Search Element Electronics products" do?

Search the Element Electronics US catalogue (TVs, projectors, monitors, sound bars, appliances) by free-text query, with the site's sort orders, one page of up to 24 results at a time. Returns per product its id, name, model number, URL, picture, stock state and the site's product categories. Element sells through other retailers and shows no price, so price is always null. A query with no match returns an empty list; a page past the last one returns an empty list with has_next_page false.

### How do I automatically search Element Electronics products on elementelectronics.com?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/search-products

### Is there a elementelectronics.com API to search Element Electronics products?

You do not need one. "Search Element Electronics products" drives the real elementelectronics.com pages in a browser, so it works whether or not elementelectronics.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, has_next_page.

### Do I need to be logged in to elementelectronics.com?

No. It only uses pages of elementelectronics.com that are reachable without signing in.

### Does it change anything on elementelectronics.com, or only read data?

It only reads. It looks things up on elementelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elementelectronics.com/search-products
