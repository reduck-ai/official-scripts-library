# Search Lidl France products

Automatically search Lidl France products on lidl.fr. Search the Lidl France online shop (lidl.fr) by free-text query, with the page's sort orders and filters (brand, price range, category, rating, availability and the others the search offers). Returns one page of 48 results: each product's id, URL, name, brand, price in euros, price before discount when the card shows one (earlier, recommended or bundle price), discount, pictures, stock badge, rating and review count, and badges; plus the total count, has_next_page, the sort orders and the filters with their values to pass back. Lidl answers a query it does not know with loosely related products; filters that match nothing give an empty list. When Lidl refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: lidl.fr
- Address: `reduck/lidl.fr/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lidl.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lidl.fr/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevancy (Pertinence, the default), price (ascending), price-desc, firstOnlineDate-desc (newest), ratingScore-desc (best rated), sh_carts-desc (best sellers), percentageDiscount-desc (best offers first).
- `filters` (array, optional): Filters of the page, each as code:value, taken from filters of an earlier call for the same query, for example "brand:SILVERCREST", "price:5 - 30" or "ratingAverage:4.0 - 5.01".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sorts` (array, optional)
- `filters` (array, optional)

## FAQ

### What does "Search Lidl France products" do?

Search the Lidl France online shop (lidl.fr) by free-text query, with the page's sort orders and filters (brand, price range, category, rating, availability and the others the search offers). Returns one page of 48 results: each product's id, URL, name, brand, price in euros, price before discount when the card shows one (earlier, recommended or bundle price), discount, pictures, stock badge, rating and review count, and badges; plus the total count, has_next_page, the sort orders and the filters with their values to pass back. Lidl answers a query it does not know with loosely related products; filters that match nothing give an empty list. When Lidl refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Lidl France products on lidl.fr?

Ask an AI agent connected to Reduck to run reduck/lidl.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.fr/search-products

### Is there a lidl.fr API to search Lidl France products?

You do not need one. "Search Lidl France products" drives the real lidl.fr pages in a browser, so it works whether or not lidl.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, has_next_page, total_results.

### Do I need to be logged in to lidl.fr?

No. It only uses pages of lidl.fr that are reachable without signing in.

### Does it change anything on lidl.fr, or only read data?

It only reads. It looks things up on lidl.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lidl.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lidl.fr/search-products
