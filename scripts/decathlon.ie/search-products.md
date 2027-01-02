# Search Decathlon Ireland products

Automatically search Decathlon Ireland products on decathlon.ie. Search Decathlon Ireland (decathlon.ie, English site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as buying several), badges, rating, review count, picture, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, colour, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Ireland product, which also gives the price of each quantity of a coupon.

- Site: decathlon.ie
- Address: `reduck/decathlon.ie/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ie/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/search-products
```

## Input

- `query` (string, required): Free-text search, for example "tent" or "football".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search for the same query (for example "attributes.brandId:674|GARMIN_", or "f-color_black" for a query that opens a category page). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: EUR.
- `product_url` (string | null, required): The product page the site opened for this query instead of search results: the only item is that product. Null otherwise.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null otherwise. A category page does not take the sort.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Ireland products" do?

Search Decathlon Ireland (decathlon.ie, English site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as buying several), badges, rating, review count, picture, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, colour, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Ireland product, which also gives the price of each quantity of a coupon.

### How do I automatically search Decathlon Ireland products on decathlon.ie?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/search-products

### Is there a decathlon.ie API to search Decathlon Ireland products?

You do not need one. "Search Decathlon Ireland products" drives the real decathlon.ie pages in a browser, so it works whether or not decathlon.ie offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, product_url, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.ie?

No. It only uses pages of decathlon.ie that are reachable without signing in.

### Does it change anything on decathlon.ie, or only read data?

It only reads. It looks things up on decathlon.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ie/search-products
