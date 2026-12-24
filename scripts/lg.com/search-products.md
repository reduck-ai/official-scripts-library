# Search LG US products

Automatically search LG US products on lg.com. Search the products of the LG US store (lg.com/us) by free-text query, with the store's own filters (category, color, price range, minimum rating) and sort orders (best match, customer rating, new arrivals, price low to high, price high to low). zipCode sets the US ZIP code to deliver to: the order of the results, the stock and the delivery lines are for that place, which ships_to names; a ZIP code the store does not know is refused. Returns up to limit items with model, product id, name, URL, image, price, price before a discount when the store shows one, rating, review count, stock, delivery and the promotions the product belongs to, plus total_results and the filter values the store offers for this search (pass them back as category or color). A query with no match returns items empty. The store returns at most 300 products for one search: has_more says when it holds more than were returned.

- Site: lg.com
- Address: `reduck/lg.com/search-products`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example oled tv.
- `sort` (string, optional): best_match (default), rating (customer rating), newest (new arrivals), price_asc (low to high), price_desc (high to low).
- `color` (array, optional): Color values from filters (id ec_color) of an earlier call. Several values are alternatives.
- `limit` (integer, optional): Maximum number of items to return, up to 300.
- `zipCode` (string, optional): US ZIP code to deliver to, for example 10001. Stock and delivery are for this place. Default: the one the store picks from the browser's location.
- `category` (array, optional): Category values from filters (id ec_category) of an earlier call, for example OLED TVs. Several values are alternatives.
- `price_max` (number, optional): Maximum price in US dollars (excluded).
- `price_min` (number, optional): Minimum price in US dollars.
- `min_rating` (integer, optional): Keep products rated this many stars or more, as the store's rating filter does.

## Output

- `url` (string, required)
- `items` (array, required): The products in the store's order.
- `query` (string, required)
- `filters` (array, required): The filters the store offers for this search, with their values and counts.
- `currency` (string, required)
- `has_more` (boolean, required): True when the store holds more products than were returned.
- `total_results` (integer, required): Number of products the store finds for this search and these filters.

## FAQ

### What does "Search LG US products" do?

Search the products of the LG US store (lg.com/us) by free-text query, with the store's own filters (category, color, price range, minimum rating) and sort orders (best match, customer rating, new arrivals, price low to high, price high to low). zipCode sets the US ZIP code to deliver to: the order of the results, the stock and the delivery lines are for that place, which ships_to names; a ZIP code the store does not know is refused. Returns up to limit items with model, product id, name, URL, image, price, price before a discount when the store shows one, rating, review count, stock, delivery and the promotions the product belongs to, plus total_results and the filter values the store offers for this search (pass them back as category or color). A query with no match returns items empty. The store returns at most 300 products for one search: has_more says when it holds more than were returned.

### How do I automatically search LG US products on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/search-products

### Is there a lg.com API to search LG US products?

You do not need one. "Search LG US products" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, color, limit, zipCode, category, price_max, price_min, min_rating.

### What does it return?

It returns url, items, query, filters, currency, has_more, total_results.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It only reads. It looks things up on lg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/search-products
