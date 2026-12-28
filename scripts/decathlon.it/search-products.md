# Search Decathlon Italy products

Automatically search Decathlon Italy products on decathlon.it. Search Decathlon Italy (decathlon.it, Italian site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less: a promo code, several units or a Decathlon membership), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, fails with an error that gives that page's link. A query with no match gives an empty list. Pass a link to Get Decathlon Italy product. Texts are in Italian.

- Site: decathlon.it
- Address: `reduck/decathlon.it/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.it/search-products
```

## Input

- `query` (string, required): Free-text search, for example "tenda" or "pallone da calcio".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search (for example "attributes.brandId:11|ADIDAS_"). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: EUR.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results. A category page does not take the sort.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Italy products" do?

Search Decathlon Italy (decathlon.it, Italian site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less: a promo code, several units or a Decathlon membership), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, fails with an error that gives that page's link. A query with no match gives an empty list. Pass a link to Get Decathlon Italy product. Texts are in Italian.

### How do I automatically search Decathlon Italy products on decathlon.it?

Ask an AI agent connected to Reduck to run reduck/decathlon.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.it/search-products

### Is there a decathlon.it API to search Decathlon Italy products?

You do not need one. "Search Decathlon Italy products" drives the real decathlon.it pages in a browser, so it works whether or not decathlon.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.it?

No. It only uses pages of decathlon.it that are reachable without signing in.

### Does it change anything on decathlon.it, or only read data?

It only reads. It looks things up on decathlon.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.it/search-products
