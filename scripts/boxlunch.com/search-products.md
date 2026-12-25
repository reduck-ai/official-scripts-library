# Search BoxLunch products

Automatically search BoxLunch products on boxlunch.com. Search BoxLunch (boxlunch.com, US) products by keywords, with the site's sort orders, a price range and its filters (gender, license, color, size, customer rating, clearance, product type): id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels, rating and image of each, plus the total count and the number of pages. Run it with with_refinements to get the filters offered for a search and their values; a filter or value BoxLunch does not know gives an empty list. A search with no match gives an empty list and a zero total, and a page past the last one gives an empty list. A product id as keywords gives that one product, with redirected_to. Keywords that BoxLunch answers with a page that lists no product (for example "gift card") fail with a message that gives that page. Stock, review count and delivery are on the product page: Get BoxLunch product gives them.

- Site: boxlunch.com
- Address: `reduck/boxlunch.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boxlunch.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/search-products
```

## Input

- `query` (string, required): Keywords, for example "loungefly backpack".
- `page` (integer, optional): Results page.
- `sort` (string, optional): Sort order. Omit for the page's own (featured).
- `limit` (integer, optional): Products a page.
- `price_max` (number, optional): Maximum price, in US dollars, as BoxLunch filters it (before some promotions).
- `price_min` (number, optional): Minimum price, in US dollars, as BoxLunch filters it (before some promotions).
- `refinements` (array, optional): Filters as id:value, for example "gender:Mens" or "license:Marvel", taken from refinements of a search run with with_refinements. Values of one filter are alternatives; different filters all apply.
- `with_refinements` (boolean, optional): True to get in refinements the filters BoxLunch offers for this search (gender, license, color, size, rating, clearance, product type), with their values.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `pages` (integer, required)
- `query` (string, required)
- `total` (integer, required): Number of products that match, on all pages.
- `refinements` (array, required): The filters offered for this search. Empty unless with_refinements is true.
- `redirected_to` (string | null, required): The page BoxLunch opens for these keywords, when it is not a search page (a product id opens the product).

## FAQ

### What does "Search BoxLunch products" do?

Search BoxLunch (boxlunch.com, US) products by keywords, with the site's sort orders, a price range and its filters (gender, license, color, size, customer rating, clearance, product type): id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels, rating and image of each, plus the total count and the number of pages. Run it with with_refinements to get the filters offered for a search and their values; a filter or value BoxLunch does not know gives an empty list. A search with no match gives an empty list and a zero total, and a page past the last one gives an empty list. A product id as keywords gives that one product, with redirected_to. Keywords that BoxLunch answers with a page that lists no product (for example "gift card") fail with a message that gives that page. Stock, review count and delivery are on the product page: Get BoxLunch product gives them.

### How do I automatically search BoxLunch products on boxlunch.com?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/search-products

### Is there a boxlunch.com API to search BoxLunch products?

You do not need one. "Search BoxLunch products" drives the real boxlunch.com pages in a browser, so it works whether or not boxlunch.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements, with_refinements.

### What does it return?

It returns url, page, items, pages, query, total, refinements, redirected_to.

### Do I need to be logged in to boxlunch.com?

No. It only uses pages of boxlunch.com that are reachable without signing in.

### Does it change anything on boxlunch.com, or only read data?

It only reads. It looks things up on boxlunch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boxlunch.com/search-products
