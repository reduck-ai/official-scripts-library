# Search Decathlon Austria products

Automatically search Decathlon Austria products on decathlon.at. Search Decathlon Austria (decathlon.at, German site, prices in euros; sports retailer) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as buying several), promotion dates and price notes as written, badges, rating, review count, picture, seller, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport and more), each value with its result count and the facet to pass back in facets. For the name of a sport alone (for example "yoga" or "laufen"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("yogamatte") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. A query the site sends to a page with no products, such as its gift card page, fails with an error that gives that page's link. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Austria product, which takes one and also gives the full terms of a coupon. Texts are in German.

- Site: decathlon.at
- Address: `reduck/decathlon.at/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.at/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.at/search-products
```

## Input

- `query` (string, required): Free-text search, for example "wanderrucksack" or "laufschuhe herren".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search with the same query (for example "attributes.brandId:1592|QUECHUA_", or "f-brand_domyos" on a category page). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: EUR.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Austria products" do?

Search Decathlon Austria (decathlon.at, German site, prices in euros; sports retailer) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as buying several), promotion dates and price notes as written, badges, rating, review count, picture, seller, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport and more), each value with its result count and the facet to pass back in facets. For the name of a sport alone (for example "yoga" or "laufen"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("yogamatte") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. A query the site sends to a page with no products, such as its gift card page, fails with an error that gives that page's link. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Austria product, which takes one and also gives the full terms of a coupon. Texts are in German.

### How do I automatically search Decathlon Austria products on decathlon.at?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/search-products

### Is there a decathlon.at API to search Decathlon Austria products?

You do not need one. "Search Decathlon Austria products" drives the real decathlon.at pages in a browser, so it works whether or not decathlon.at offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.at?

No. It only uses pages of decathlon.at that are reachable without signing in.

### Does it change anything on decathlon.at, or only read data?

It only reads. It looks things up on decathlon.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.at/search-products
