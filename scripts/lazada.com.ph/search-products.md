# Search Lazada Philippines products

Automatically search Lazada Philippines products on lazada.com.ph. Search Lazada Philippines by free-text query, with the site's filters: category, brand, price range in PHP, minimum rating, shipped-from location and service or promotion (LazFlash, free shipping, LazMall...), and its sort (best match, price low to high, price high to low). Returns one page of up to 40 results: each product's item id, name, URL, pictures, price and price before discount in PHP, discount label, rating, review count, units sold as the card shows it, location, brand, seller, stock and whether it is sponsored. Also returns the result count of the site's answer (the page header can show a larger count), has_next_page, and the values each filter takes for this query in filters. Lazada answers almost every query with loosely related products, and keeps showing them past the last page: has_next_page is false there.

- Site: lazada.com.ph
- Address: `reduck/lazada.com.ph/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.com.ph/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 40 results a page. has_next_page says when to stop.
- `sort` (string, optional): popularity (best match, the default), priceasc (price low to high), pricedesc (price high to low).
- `brand` (string, optional): A brand value from filters (arg brand) of an earlier search, for example aquaflask.
- `rating` (integer, optional): Keep products rated this many stars and up.
- `service` (array, optional): Service values from filters (arg service), for example flashsale or freeShipping.
- `category` (string, optional): A category value from filters (arg category) of an earlier search, for example sports-water-bottles.
- `location` (array, optional): Location values from filters (arg location). Several values are alternatives.
- `price_max` (number, optional): In PHP.
- `price_min` (number, optional): In PHP.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required): The values each filter takes for this search.
- `currency` (string, required): PHP.
- `has_next_page` (boolean, required)
- `total_results` (number | null, optional): The number of products the site counts for the search.

## FAQ

### What does "Search Lazada Philippines products" do?

Search Lazada Philippines by free-text query, with the site's filters: category, brand, price range in PHP, minimum rating, shipped-from location and service or promotion (LazFlash, free shipping, LazMall...), and its sort (best match, price low to high, price high to low). Returns one page of up to 40 results: each product's item id, name, URL, pictures, price and price before discount in PHP, discount label, rating, review count, units sold as the card shows it, location, brand, seller, stock and whether it is sponsored. Also returns the result count of the site's answer (the page header can show a larger count), has_next_page, and the values each filter takes for this query in filters. Lazada answers almost every query with loosely related products, and keeps showing them past the last page: has_next_page is false there.

### How do I automatically search Lazada Philippines products on lazada.com.ph?

Ask an AI agent connected to Reduck to run reduck/lazada.com.ph/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/search-products

### Is there a lazada.com.ph API to search Lazada Philippines products?

You do not need one. "Search Lazada Philippines products" drives the real lazada.com.ph pages in a browser, so it works whether or not lazada.com.ph offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, rating, service, category, location, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to lazada.com.ph?

No. It only uses pages of lazada.com.ph that are reachable without signing in.

### Does it change anything on lazada.com.ph, or only read data?

It only reads. It looks things up on lazada.com.ph and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.com.ph/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.com.ph/search-products
