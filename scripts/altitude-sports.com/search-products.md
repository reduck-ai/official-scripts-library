# Search Altitude Sports products

Automatically search Altitude Sports products on altitude-sports.com. Search the products of Altitude Sports (Canadian outdoor store, prices in CAD), 48 a page: each product's id, URL, name, brand, price, price before a discount and discount badge, picture, colours, "New" badge, rating and review count. Optional sort, page and filters (gender, brand, size, activity, colour, category, Shop Canadian) taken from the filters the result returns. When the store answers a search with a category page or a product page, the products of that page are returned and redirected_to says where it went. An empty list means the store found nothing.

- Site: altitude-sports.com
- Address: `reduck/altitude-sports.com/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altitude-sports.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): Page of results, 48 a page.
- `sort` (string, optional): Sort of the store: featured (default), discount, price_asc, price_desc, rating, newest, best_selling.
- `filters` (object, optional): Filters as {filter id: [values]}, ids and values from filters of an earlier result, e.g. {"target_audience": ["Women"], "brand": ["Patagonia"]}.

## Output

- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required)
- `total_results` (integer, required)
- `url` (string, optional)
- `filters` (array, optional)
- `has_more` (boolean, optional)
- `query_used` (string | null, optional): The words the store searched instead, when it relaxed the query.
- `redirected_to` (string | null, optional)

## FAQ

### What does "Search Altitude Sports products" do?

Search the products of Altitude Sports (Canadian outdoor store, prices in CAD), 48 a page: each product's id, URL, name, brand, price, price before a discount and discount badge, picture, colours, "New" badge, rating and review count. Optional sort, page and filters (gender, brand, size, activity, colour, category, Shop Canadian) taken from the filters the result returns. When the store answers a search with a category page or a product page, the products of that page are returned and redirected_to says where it went. An empty list means the store found nothing.

### How do I automatically search Altitude Sports products on altitude-sports.com?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/search-products

### Is there a altitude-sports.com API to search Altitude Sports products?

You do not need one. "Search Altitude Sports products" drives the real altitude-sports.com pages in a browser, so it works whether or not altitude-sports.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, filters, currency, has_more, query_used, redirected_to, total_results.

### Do I need to be logged in to altitude-sports.com?

No. It only uses pages of altitude-sports.com that are reachable without signing in.

### Does it change anything on altitude-sports.com, or only read data?

It only reads. It looks things up on altitude-sports.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altitude-sports.com/search-products
