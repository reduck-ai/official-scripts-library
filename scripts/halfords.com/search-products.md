# Search Halfords products

Automatically search Halfords products on halfords.com. Search Halfords (halfords.com, UK) by free-text query, with the site's sort orders and filters (brand, product type, gender, material and the others it offers for the search, rating, price range). Returns one page of 18 results: id, link, name, brand, price and price before a discount in pounds sterling, pictures, rating, review count, badges and offer texts, plus the total count, has_next_page and the filter values the site offers. A product sold in several sizes can show the lowest price of its versions ("From £70.20" in price_text). For some words Halfords opens one of its category pages instead of a search: redirect_url then gives that page, the results are its products, 24 a page, and a sort or a filter is refused; when that page lists no products, the run fails with an error that names it. Halfords matches words loosely, so an odd query can still return products. The results show no stock and no delivery place: Get Halfords product gives them for a postcode.

- Site: halfords.com
- Address: `reduck/halfords.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/halfords.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/halfords.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 18 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `filters` (array, optional): Filters as name:value, from the filters of an earlier answer to the same query, for example "Brand:Apollo". Values of one name are alternatives; different names all apply.
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `min_rating` (integer, optional): Only products rated this many stars or more.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search. Empty on a category page.
- `currency` (string, required)
- `redirect_url` (string | null, required): The category page that Halfords opens for these words. Null for a search.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Halfords products" do?

Search Halfords (halfords.com, UK) by free-text query, with the site's sort orders and filters (brand, product type, gender, material and the others it offers for the search, rating, price range). Returns one page of 18 results: id, link, name, brand, price and price before a discount in pounds sterling, pictures, rating, review count, badges and offer texts, plus the total count, has_next_page and the filter values the site offers. A product sold in several sizes can show the lowest price of its versions ("From £70.20" in price_text). For some words Halfords opens one of its category pages instead of a search: redirect_url then gives that page, the results are its products, 24 a page, and a sort or a filter is refused; when that page lists no products, the run fails with an error that names it. Halfords matches words loosely, so an odd query can still return products. The results show no stock and no delivery place: Get Halfords product gives them for a postcode.

### How do I automatically search Halfords products on halfords.com?

Ask an AI agent connected to Reduck to run reduck/halfords.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/search-products

### Is there a halfords.com API to search Halfords products?

You do not need one. "Search Halfords products" drives the real halfords.com pages in a browser, so it works whether or not halfords.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min, min_rating.

### What does it return?

It returns url, page, items, query, filters, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to halfords.com?

No. It only uses pages of halfords.com that are reachable without signing in.

### Does it change anything on halfords.com, or only read data?

It only reads. It looks things up on halfords.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/halfords.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/halfords.com/search-products
