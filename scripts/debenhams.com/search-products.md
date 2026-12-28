# Search Debenhams products

Automatically search Debenhams products on debenhams.com. Search Debenhams (debenhams.com, the United Kingdom store) by keywords, one page of 40 results at a time, with the site's sort orders, a price range and its filters (colour, brand, size, department and others). Each result gives its product id and link (get-product takes both), name, brand, price in pounds, the price before the discount and the discount label, the coupon (the promotion code to type and what it saves, not taken off price), rating and review count, picture, colours, and the Preloved label of second-hand products as condition. When sizes or colours differ in price, price is the lowest one and price_text says "From". The filters of the search come back in filters, each value ready to pass back. A result shows no stock or delivery line, so availability, delivery and shipping_price are null; get-product gives them. The sponsored products that the site adds between the results are left out. For some words, such as a brand, Debenhams opens the page of that category: its products are returned and redirected_to gives the page. For others it opens an editorial page with no product list: the run then fails with cause "landing_page" and gives that page. The site answers most unknown words with loosely related products. No match, or a page past the last one, gives an empty list.

- Site: debenhams.com
- Address: `reduck/debenhams.com/search-products`
- Updated: 2026-12-27 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/debenhams.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/debenhams.com/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): Result page, 40 results each. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: relevance (the default), best sellers, newness, price low to high, price high to low, top rated.
- `filters` (array, optional): The site's filters, each as id:value, from filters of an earlier call for the same words, for example "colourFacets:black", "collection:Coast" (brand) or "isNextDay:true". Values of one id are alternatives; different ids all apply.
- `price_max` (integer, optional): Highest price, in whole pounds. As for price_min, one colour or size in the range is enough.
- `price_min` (integer, optional): Lowest price, in whole pounds. The site keeps a product when any of its colours or sizes is in the range, so a card can show the price of another one.

## Output

- `url` (string, required): The page read.
- `page` (integer, required)
- `items` (array, required): The results, in page order, without the sponsored products.
- `query` (string, required)
- `filters` (array, required): The filters of this search. Pass one back as id:value.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The category page that Debenhams opens for these words instead of a search. Null for a normal search.
- `total_results` (integer, required): The number of products the site counts for the search.

## FAQ

### What does "Search Debenhams products" do?

Search Debenhams (debenhams.com, the United Kingdom store) by keywords, one page of 40 results at a time, with the site's sort orders, a price range and its filters (colour, brand, size, department and others). Each result gives its product id and link (get-product takes both), name, brand, price in pounds, the price before the discount and the discount label, the coupon (the promotion code to type and what it saves, not taken off price), rating and review count, picture, colours, and the Preloved label of second-hand products as condition. When sizes or colours differ in price, price is the lowest one and price_text says "From". The filters of the search come back in filters, each value ready to pass back. A result shows no stock or delivery line, so availability, delivery and shipping_price are null; get-product gives them. The sponsored products that the site adds between the results are left out. For some words, such as a brand, Debenhams opens the page of that category: its products are returned and redirected_to gives the page. For others it opens an editorial page with no product list: the run then fails with cause "landing_page" and gives that page. The site answers most unknown words with loosely related products. No match, or a page past the last one, gives an empty list.

### How do I automatically search Debenhams products on debenhams.com?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/search-products

### Is there a debenhams.com API to search Debenhams products?

You do not need one. "Search Debenhams products" drives the real debenhams.com pages in a browser, so it works whether or not debenhams.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, redirected_to, total_results.

### Do I need to be logged in to debenhams.com?

No. It only uses pages of debenhams.com that are reachable without signing in.

### Does it change anything on debenhams.com, or only read data?

It only reads. It looks things up on debenhams.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/debenhams.com/search-products
