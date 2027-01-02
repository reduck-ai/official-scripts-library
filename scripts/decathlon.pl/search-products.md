# Search Decathlon Poland products

Automatically search Decathlon Poland products on decathlon.pl. Search Decathlon Poland (decathlon.pl, Polish site, prices in Polish zloty; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in PLN, discount, the small lines under the price (lowest price before the discount, catalogue price) and the promotion dates as written, the coupon the card shows (what to do to pay less, such as buying several with a code), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), condition, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the store-wide offers of the site's banner, the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. For the name of a sport alone (for example "rower"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("rower górski") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Poland product, which takes one. Texts are in Polish.

- Site: decathlon.pl
- Address: `reduck/decathlon.pl/search-products`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/search-products
```

## Input

- `query` (string, required): Free-text search, for example "plecak turystyczny" or "buty do biegania".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search with the same query (for example "attributes.brandId:461|DEUTER_", or "f-brand_btwin" on a category page). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: PLN.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results.
- `store_offers` (array, required): The offers of the banner above every page of the store, as written, such as a code for the mobile app. They are not about one product.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Poland products" do?

Search Decathlon Poland (decathlon.pl, Polish site, prices in Polish zloty; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in PLN, discount, the small lines under the price (lowest price before the discount, catalogue price) and the promotion dates as written, the coupon the card shows (what to do to pay less, such as buying several with a code), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), condition, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the store-wide offers of the site's banner, the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. For the name of a sport alone (for example "rower"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("rower górski") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Poland product, which takes one. Texts are in Polish.

### How do I automatically search Decathlon Poland products on decathlon.pl?

Ask an AI agent connected to Reduck to run reduck/decathlon.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/search-products

### Is there a decathlon.pl API to search Decathlon Poland products?

You do not need one. "Search Decathlon Poland products" drives the real decathlon.pl pages in a browser, so it works whether or not decathlon.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, store_offers, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.pl?

No. It only uses pages of decathlon.pl that are reachable without signing in.

### Does it change anything on decathlon.pl, or only read data?

It only reads. It looks things up on decathlon.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.pl/search-products
