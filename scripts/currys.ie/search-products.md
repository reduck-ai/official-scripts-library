# Search Currys Ireland products

Automatically search Currys Ireland products on currys.ie. Search Currys Ireland (currys.ie) by free-text query, with the site's sort orders, page size, a price range and the filters it offers for the list (brand, price ranges, delivery or collection and the product's own attributes). Returns one page of products: product number, name, link, brand, barcode number, price and price before the reduction in euros, the coupon or voucher code that lowers the price, the card's offer line, rating, review count, image, key features, the card's delivery and store collection lines, stock status, condition for a refurbished item, category path and a flag for paid placements, plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. Give an Eircode to get the delivery and the nearest store for that place. Currys sends some queries to one of its category pages, or to the page of the one product that matches: redirect_url then gives that page, and the results are what it sells. The site answers a query with no exact match with products it finds close to it. Filters that leave nothing return an empty list.

- Site: currys.ie
- Address: `reduck/currys.ie/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/currys.ie/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/currys.ie/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (best match, the default), price_asc, price_desc, newest (newest arrivals).
- `filters` (array, optional): Filters, each as field:value exactly as the filter of a value in facets gives it, for example "brand:SONY". Values of one field are alternatives; different fields all apply.
- `zipCode` (string, optional): A full Eircode of Ireland, for example D02 AF30: delivery and store collection are then those of that place. Without it, the cards give their lines for the whole country.
- `page_size` (integer, optional): Products a page, as the site offers: 20, 30 or 50.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required): The page that gave the results.
- `page` (integer, required)
- `items` (array, required): Products of this page in the site's order, paid placements included and marked. Empty when nothing matches.
- `query` (string, required)
- `facets` (array, required): The filter values the site offers for this list, grouped by filter, with the filter string to pass back in filters.
- `currency` (string, required): The currency of prices, as a code: EUR.
- `page_count` (integer | null, required)
- `redirect_url` (string | null, required): Set when Currys opened one of its category pages, or one product's page, for this query instead of the search results. Null for a normal search.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null for a page past the last one: the site gives no count there.

## FAQ

### What does "Search Currys Ireland products" do?

Search Currys Ireland (currys.ie) by free-text query, with the site's sort orders, page size, a price range and the filters it offers for the list (brand, price ranges, delivery or collection and the product's own attributes). Returns one page of products: product number, name, link, brand, barcode number, price and price before the reduction in euros, the coupon or voucher code that lowers the price, the card's offer line, rating, review count, image, key features, the card's delivery and store collection lines, stock status, condition for a refurbished item, category path and a flag for paid placements, plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. Give an Eircode to get the delivery and the nearest store for that place. Currys sends some queries to one of its category pages, or to the page of the one product that matches: redirect_url then gives that page, and the results are what it sells. The site answers a query with no exact match with products it finds close to it. Filters that leave nothing return an empty list.

### How do I automatically search Currys Ireland products on currys.ie?

Ask an AI agent connected to Reduck to run reduck/currys.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/search-products

### Is there a currys.ie API to search Currys Ireland products?

You do not need one. "Search Currys Ireland products" drives the real currys.ie pages in a browser, so it works whether or not currys.ie offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, page_size, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, currency, page_count, redirect_url, has_next_page, total_results.

### Do I need to be logged in to currys.ie?

No. It only uses pages of currys.ie that are reachable without signing in.

### Does it change anything on currys.ie, or only read data?

It only reads. It looks things up on currys.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/currys.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/currys.ie/search-products
