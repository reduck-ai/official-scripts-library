# Search FLO products

Automatically search FLO products on flo.com.tr. Search FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, by free text, with the shop's own sort orders and filters: price range, products with a coupon, and any filter of its left column (category, gender, size, brand, colour, material, seller). Returns one page of up to 24 results: name, brand, link, price in Turkish lira, price before the discount, discount and campaign labels, pictures, badges, sizes with their stock, rating, review count and delivery line. price is the price to pay as the card shows it: price_label is "Sepette" when it applies in the cart. shipping_price is 0 when the card says shipping is free, else null. Set include_filters to get the values that filters takes for this search. A search that the shop answers with a product page returns that one product. A search with no match returns an empty list; a page past the last one is refused. The shop names no delivery place, so ships_to is null.

- Site: flo.com.tr
- Address: `reduck/flo.com.tr/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flo.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/search-products
```

## Input

- `query` (string, required): Free-text search, in Turkish for the best results (for example "kadın bot"), a brand, or a product code.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best sellers, most favourited, most reviewed, newest, highest price, lowest price, highest discount. Omit for the shop's recommended order.
- `limit` (integer, optional): Maximum number of results to return from the page.
- `filters` (array, optional): Filters as group:value, for example "cinsiyet:Kadın", "beden:38" or "marka:2794342747", taken from the filters of an earlier call with include_filters. Several values of one group widen it.
- `price_max` (integer, optional): Maximum price, in Turkish lira.
- `price_min` (integer, optional): Minimum price, in Turkish lira.
- `with_coupon` (boolean, optional): Only products that have a coupon (Kuponlu Ürünler).
- `include_filters` (boolean, optional): Also return the filters the shop offers for this search, with their values.

## Output

- `url` (string, required): The page the results come from.
- `page` (integer, required)
- `items` (array, required): The results, in page order.
- `query` (string, required)
- `filters` (array | null, required): The filters the shop offers for this search. Null unless include_filters is set, or when the shop opens a product page.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products the shop counts for this search. Null when it opens a product page instead.
- `title` (string | null, optional): The heading of the results page.

## FAQ

### What does "Search FLO products" do?

Search FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, by free text, with the shop's own sort orders and filters: price range, products with a coupon, and any filter of its left column (category, gender, size, brand, colour, material, seller). Returns one page of up to 24 results: name, brand, link, price in Turkish lira, price before the discount, discount and campaign labels, pictures, badges, sizes with their stock, rating, review count and delivery line. price is the price to pay as the card shows it: price_label is "Sepette" when it applies in the cart. shipping_price is 0 when the card says shipping is free, else null. Set include_filters to get the values that filters takes for this search. A search that the shop answers with a product page returns that one product. A search with no match returns an empty list; a page past the last one is refused. The shop names no delivery place, so ships_to is null.

### How do I automatically search FLO products on flo.com.tr?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/search-products

### Is there a flo.com.tr API to search FLO products?

You do not need one. "Search FLO products" drives the real flo.com.tr pages in a browser, so it works whether or not flo.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min, with_coupon, include_filters.

### What does it return?

It returns url, page, items, query, title, filters, currency, has_next_page, total_results.

### Do I need to be logged in to flo.com.tr?

No. It only uses pages of flo.com.tr that are reachable without signing in.

### Does it change anything on flo.com.tr, or only read data?

It only reads. It looks things up on flo.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flo.com.tr/search-products
