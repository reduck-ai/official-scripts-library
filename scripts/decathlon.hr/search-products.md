# Search Decathlon Croatia products

Automatically search Decathlon Croatia products on decathlon.hr. Search Decathlon Croatia (decathlon.hr, Croatian site, prices in euros) by free-text query, with the site's own sort orders, price range and filters. Returns one page of 24 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and the price before a discount in euros, the discount and the notes under the price as written, badges, rating, review count, picture and seller. Also returns the filters the page offers (on sale, size, brand, product type, gender, sport, color), each value with its result count and the facet to pass back in facets. A query the site sends to a category page (for example "ruksak") returns that category's products, with its link in category_url. A query the site sends to one product's page, such as the ID a product page shows, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The cards show no stock or delivery line, and the search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Croatia product. Texts are in Croatian.

- Site: decathlon.hr
- Address: `reduck/decathlon.hr/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/search-products
```

## Input

- `query` (string, required): Free-text search, for example "vodootporna jakna" or "garmin".
- `page` (integer, optional): Page of results, 24 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, best offers, best rated, newest. In a price order, the site can place a reduced product away from its reduced price.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search with the same query (for example "brand:QUECHUA" or "sale:On sale"). Values of one filter are combined.
- `maxPrice` (integer, optional): Highest price, in whole euros.
- `minPrice` (integer, optional): Lowest price, in whole euros.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: EUR.
- `product_url` (string | null, required): The product page the site opened for this query. Null otherwise.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query, whose products the items are. Null for ordinary search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null past the last page, where the site states no count.
- `price_range` (object, optional): The bounds of the page's price filter, in euros.

## FAQ

### What does "Search Decathlon Croatia products" do?

Search Decathlon Croatia (decathlon.hr, Croatian site, prices in euros) by free-text query, with the site's own sort orders, price range and filters. Returns one page of 24 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and the price before a discount in euros, the discount and the notes under the price as written, badges, rating, review count, picture and seller. Also returns the filters the page offers (on sale, size, brand, product type, gender, sport, color), each value with its result count and the facet to pass back in facets. A query the site sends to a category page (for example "ruksak") returns that category's products, with its link in category_url. A query the site sends to one product's page, such as the ID a product page shows, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The cards show no stock or delivery line, and the search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Croatia product. Texts are in Croatian.

### How do I automatically search Decathlon Croatia products on decathlon.hr?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/search-products

### Is there a decathlon.hr API to search Decathlon Croatia products?

You do not need one. "Search Decathlon Croatia products" drives the real decathlon.hr pages in a browser, so it works whether or not decathlon.hr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets, maxPrice, minPrice.

### What does it return?

It returns page, items, query, filters, currency, price_range, product_url, total_pages, category_url, has_next_page, total_results.

### Do I need to be logged in to decathlon.hr?

No. It only uses pages of decathlon.hr that are reachable without signing in.

### Does it change anything on decathlon.hr, or only read data?

It only reads. It looks things up on decathlon.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.hr/search-products
