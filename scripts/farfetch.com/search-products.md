# Search Farfetch products

Automatically search Farfetch products on farfetch.com. Search Farfetch's French store (in French, prices in EUR) by free-text query in one department (women, men or kids), with the site's sort and its filters: price range, brands, categories, colors and discount range. Returns one page of up to 96 products: id, URL, name, brand and its id, price, list price and discount when reduced, images, label (such as Pre-Owned or the new-season label), condition, available sizes, stock quantity, and the card's delivery line on the cards the page draws first. Also returns the total count, has_next_page and the filters the site offers for the search, with the ids that categories and colors take. Farfetch shows no ratings, and a card shows no delivery price.

- Site: farfetch.com
- Address: `reduck/farfetch.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farfetch.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farfetch.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 96 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: the site's own selection.
- `brands` (array, optional): Brand ids, from the brand_id of items.
- `colors` (array, optional): Color ids, from the COLORS values of filters.
- `gender` (string, optional): The department to search in.
- `discount` (string, optional): A discount range in percent, as min-max from the DISCOUNT_RANGES values of filters ("30-50"). "0-0" keeps the full-price items.
- `price_max` (number, optional): Maximum price, in the store's currency (EUR).
- `price_min` (number, optional): Minimum price, in the store's currency (EUR).
- `categories` (array, optional): Category ids, from the CATEGORIES values of filters.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products of the page in the site's order, up to 96. Empty when nothing matches.
- `query` (string, required)
- `gender` (string, required)
- `filters` (array, required): The filters the site offers for this page, with the ids that categories and colors take, and the ranges that discount and the prices take.
- `currency` (string | null, required): ISO 4217 code of every price of the page.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products that match, over all pages.

## FAQ

### What does "Search Farfetch products" do?

Search Farfetch's French store (in French, prices in EUR) by free-text query in one department (women, men or kids), with the site's sort and its filters: price range, brands, categories, colors and discount range. Returns one page of up to 96 products: id, URL, name, brand and its id, price, list price and discount when reduced, images, label (such as Pre-Owned or the new-season label), condition, available sizes, stock quantity, and the card's delivery line on the cards the page draws first. Also returns the total count, has_next_page and the filters the site offers for the search, with the ids that categories and colors take. Farfetch shows no ratings, and a card shows no delivery price.

### How do I automatically search Farfetch products on farfetch.com?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/search-products

### Is there a farfetch.com API to search Farfetch products?

You do not need one. "Search Farfetch products" drives the real farfetch.com pages in a browser, so it works whether or not farfetch.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, colors, gender, discount, price_max, price_min, categories.

### What does it return?

It returns url, page, items, query, gender, filters, currency, has_next_page, total_results.

### Do I need to be logged in to farfetch.com?

No. It only uses pages of farfetch.com that are reachable without signing in.

### Does it change anything on farfetch.com, or only read data?

It only reads. It looks things up on farfetch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farfetch.com/search-products
