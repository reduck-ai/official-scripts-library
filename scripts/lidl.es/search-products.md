# Search Lidl Spain products

Automatically search Lidl Spain products on lidl.es. Search the Lidl Spain online shop (lidl.es) by free-text query, with the page's sort orders and filters (brand, price range, category, rating, availability and the others the search offers). Optional: the shopper's Spanish postcode, as products and prices differ between mainland Spain (the default), the Balearic Islands and the Canary Islands. Returns one page of 48 results: each product's id, URL, name, brand, price in euros, price before discount when the card shows one (earlier or recommended price), discount, pictures, stock badge, rating and review count, badges, and the place the page names; plus the total count, has_next_page, the sort orders and the filters with their values to pass back. Lidl answers a query it does not know with loosely related products; filters that match nothing give an empty list. A postcode that does not exist fails with cause "invalid_place".

- Site: lidl.es
- Address: `reduck/lidl.es/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lidl.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lidl.es/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevancy (the default), price (ascending), price-desc, firstOnlineDate-desc (newest), ratingScore-desc (best rated), sh_carts-desc (best sellers), percentageDiscount-desc (best offers first).
- `filters` (array, optional): Filters of the page, each as code:value, taken from filters of an earlier call for the same query, for example "price:5 - 30" or "ratingAverage:4.0 - 5.01".
- `zipCode` (string, optional): Spanish postcode of the shopper, for example 07001. Lidl sets the shop nearest to it, and shows the products and prices of its zone: mainland, Balearic Islands or Canary Islands. Without it, mainland Spain.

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

### What does "Search Lidl Spain products" do?

Search the Lidl Spain online shop (lidl.es) by free-text query, with the page's sort orders and filters (brand, price range, category, rating, availability and the others the search offers). Optional: the shopper's Spanish postcode, as products and prices differ between mainland Spain (the default), the Balearic Islands and the Canary Islands. Returns one page of 48 results: each product's id, URL, name, brand, price in euros, price before discount when the card shows one (earlier or recommended price), discount, pictures, stock badge, rating and review count, badges, and the place the page names; plus the total count, has_next_page, the sort orders and the filters with their values to pass back. Lidl answers a query it does not know with loosely related products; filters that match nothing give an empty list. A postcode that does not exist fails with cause "invalid_place".

### How do I automatically search Lidl Spain products on lidl.es?

Ask an AI agent connected to Reduck to run reduck/lidl.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/search-products

### Is there a lidl.es API to search Lidl Spain products?

You do not need one. "Search Lidl Spain products" drives the real lidl.es pages in a browser, so it works whether or not lidl.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, has_next_page, total_results.

### Do I need to be logged in to lidl.es?

No. It only uses pages of lidl.es that are reachable without signing in.

### Does it change anything on lidl.es, or only read data?

It only reads. It looks things up on lidl.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lidl.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lidl.es/search-products
