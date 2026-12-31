# Search Alltricks products

Automatically search Alltricks products on alltricks.fr. Search Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros) by free-text query, with the site's own sort orders, filters and price range. Returns one page of results (24 for a search, 48 for a brand or category page), the total, whether a next page exists, and the filters this search offers with the ids to pass back in filters. Each product has its id and link (Get Alltricks product takes the link), name, brand, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code flag in coupon, badges, picture, rating, review count, seller (Alltricks or a partner shop), delivery line, condition for refurbished items, and its sizes with their own price and stock. When sizes differ in price, price is the lowest one, shown as "Dès". A query the site sends to a brand or category page (for example "garmin") returns that page's products, with its link in category_url. A query it sends to one product returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The cards name no delivery place and give no delivery price: Get Alltricks product gives the price of delivery. Texts are in French.

- Site: alltricks.fr
- Address: `reduck/alltricks.fr/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alltricks.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/search-products
```

## Input

- `query` (string, required): Free-text search query, best in French: a product, a brand, a model, a reference or an EAN.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site. A search offers relevance, price_asc, price_desc, most_viewed, rating and discount; a brand or category page offers review_count in place of most_viewed. One the page does not offer is refused, with those it offers.
- `limit` (integer, optional): Return at most this many products of the page, in its order. Omit for all of them.
- `filters` (array, optional): Filters as the ids of values in filters of an earlier call with the same query, for example "Marque:Garmin". Values of one group are alternatives; different groups all apply. One the page does not offer is refused.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.

## Output

- `url` (string, required): The page of results that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of articles the page states.
- `filters` (array, required): The filters this list offers.
- `has_next_page` (boolean, required)
- `price_range` (object | null, optional): Lowest and highest price of the list, in euros, as its price filter gives them.
- `product_url` (string | null, optional): The product page the site opened for this query. Null for a list.
- `category_url` (string | null, optional): The brand or category page the site opened for this query. Null for a list of search results.

## FAQ

### What does "Search Alltricks products" do?

Search Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros) by free-text query, with the site's own sort orders, filters and price range. Returns one page of results (24 for a search, 48 for a brand or category page), the total, whether a next page exists, and the filters this search offers with the ids to pass back in filters. Each product has its id and link (Get Alltricks product takes the link), name, brand, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code flag in coupon, badges, picture, rating, review count, seller (Alltricks or a partner shop), delivery line, condition for refurbished items, and its sizes with their own price and stock. When sizes differ in price, price is the lowest one, shown as "Dès". A query the site sends to a brand or category page (for example "garmin") returns that page's products, with its link in category_url. A query it sends to one product returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. The cards name no delivery place and give no delivery price: Get Alltricks product gives the price of delivery. Texts are in French.

### How do I automatically search Alltricks products on alltricks.fr?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/search-products

### Is there a alltricks.fr API to search Alltricks products?

You do not need one. "Search Alltricks products" drives the real alltricks.fr pages in a browser, so it works whether or not alltricks.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, filters, price_range, product_url, category_url, has_next_page.

### Do I need to be logged in to alltricks.fr?

No. It only uses pages of alltricks.fr that are reachable without signing in.

### Does it change anything on alltricks.fr, or only read data?

It only reads. It looks things up on alltricks.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alltricks.fr/search-products
