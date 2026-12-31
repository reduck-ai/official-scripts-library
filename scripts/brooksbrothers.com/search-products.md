# Search Brooks Brothers products

Automatically search Brooks Brothers products on brooksbrothers.com. Search Brooks Brothers (brooksbrothers.com, US clothing store) by free text or item number, one page of 24 products at a time, with the store's sort orders and its filters (gender, size, fit, color, collar, fabric and more). Each product has its item number and link (Get Brooks Brothers product takes both), name, price in US dollars, the struck-through price of a reduced product, the promotion that price does not include (coupon), badges, pictures, colors with a link to each, rating and review count. When the colors have different prices, price is the first of the range and price_max the last. Set include_filters to get the filter values of a search. A search with no match, or a page past the last one, returns an empty list. Some words open a page of the store that lists no products, such as gift card: the run then fails with an error that gives its link. Cards show no stock or delivery line, so these fields are null: Get Brooks Brothers product gives them. The store's search takes no ZIP code and no country.

- Site: brooksbrothers.com
- Address: `reduck/brooksbrothers.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksbrothers.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/search-products
```

## Input

- `query` (string, required): Words to search for, or an item number.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best-sellers (Most Popular), featured, new-arrivals (Newest), highest-rated-bv (Top Rated), price-low-to-high, price-high-to-low. Omit for the order of the store.
- `limit` (integer, optional): Products per page. The store shows 24.
- `refinements` (array, optional): Filters as id:value, from filters of a call with include_filters, for example "attributes.gender:Men" or "colors:Blue". Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters of the page and their values (sizes, colors, fits and more).

## Output

- `url` (string, required): The page that was read.
- `page` (integer, required)
- `items` (array, required): The products in the order of the store. Empty when the store says that nothing matches, and past the last page.
- `query` (string, required)
- `filters` (array | null, required): The filters of this page with their values, when include_filters is true. Pass id:value back in refinements.
- `heading` (string | null, required)
- `total_count` (integer | null, required): The number of products the store counts. Null when the page gives none, as past the last page.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Brooks Brothers products" do?

Search Brooks Brothers (brooksbrothers.com, US clothing store) by free text or item number, one page of 24 products at a time, with the store's sort orders and its filters (gender, size, fit, color, collar, fabric and more). Each product has its item number and link (Get Brooks Brothers product takes both), name, price in US dollars, the struck-through price of a reduced product, the promotion that price does not include (coupon), badges, pictures, colors with a link to each, rating and review count. When the colors have different prices, price is the first of the range and price_max the last. Set include_filters to get the filter values of a search. A search with no match, or a page past the last one, returns an empty list. Some words open a page of the store that lists no products, such as gift card: the run then fails with an error that gives its link. Cards show no stock or delivery line, so these fields are null: Get Brooks Brothers product gives them. The store's search takes no ZIP code and no country.

### How do I automatically search Brooks Brothers products on brooksbrothers.com?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/search-products

### Is there a brooksbrothers.com API to search Brooks Brothers products?

You do not need one. "Search Brooks Brothers products" drives the real brooksbrothers.com pages in a browser, so it works whether or not brooksbrothers.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements, include_filters.

### What does it return?

It returns url, page, items, query, filters, heading, total_count, has_next_page.

### Do I need to be logged in to brooksbrothers.com?

No. It only uses pages of brooksbrothers.com that are reachable without signing in.

### Does it change anything on brooksbrothers.com, or only read data?

It only reads. It looks things up on brooksbrothers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksbrothers.com/search-products
