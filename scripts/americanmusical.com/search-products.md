# Search American Musical Supply products

Automatically search American Musical Supply products on americanmusical.com. Search americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, by free text, with the shop's own sort orders and filters: price range, in stock, condition, brand, color and payment plan. Returns one page of results in the shop's order: name, URL, item number, price, special offer line and the earlier price it names, badges, condition (Non-Factory Sealed, Minor Blemish, Dent & Scratch), rating, review count, payment plan, reward points, picture and delivery line, with the total, has_next_page and the filters the shop offers for this search. Items is empty when the shop finds nothing. For some words the shop opens a brand, category or product page: redirected_to then gives that page, and items are its products, or the results of the search when the page lists none. The shop has no place picker: it works out the ZIP code from the visitor's address and names no place, so ships_to is null.

- Site: americanmusical.com
- Address: `reduck/americanmusical.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanmusical.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), ams_rank (popular), price (low to high), price_desc (high to low), ams_product_release_date (newest), name.
- `brand` (string, optional): One brand, as the brand filter writes it, for example "Shure" (values in filters, id ams_brand_desc).
- `color` (string, optional): One color, as the color filter writes it, for example "Black" (values in filters, id color_family).
- `in_stock` (boolean, optional): True keeps the products of the shop's In Stock filter only. False lists them all, as the shop does by default.
- `condition` (string, optional): One condition, as the condition filter writes it, for example "New", "Non-Factory Sealed", "Minor Blemish Product" or "Dent & Scratch" (values in filters, id ams_condition_family).
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.
- `payment_plan` (string, optional): One payment plan, as its filter writes it, for example "12-pay" (values in filters, id ams_payplans_allowed_on).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the shop offers for this search. Empty when items are the products of another page.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The brand, category or product page that the shop opens for these words in place of its results. Null for a plain search.
- `total_results` (integer | null, required)

## FAQ

### What does "Search American Musical Supply products" do?

Search americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, by free text, with the shop's own sort orders and filters: price range, in stock, condition, brand, color and payment plan. Returns one page of results in the shop's order: name, URL, item number, price, special offer line and the earlier price it names, badges, condition (Non-Factory Sealed, Minor Blemish, Dent & Scratch), rating, review count, payment plan, reward points, picture and delivery line, with the total, has_next_page and the filters the shop offers for this search. Items is empty when the shop finds nothing. For some words the shop opens a brand, category or product page: redirected_to then gives that page, and items are its products, or the results of the search when the page lists none. The shop has no place picker: it works out the ZIP code from the visitor's address and names no place, so ships_to is null.

### How do I automatically search American Musical Supply products on americanmusical.com?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/search-products

### Is there a americanmusical.com API to search American Musical Supply products?

You do not need one. "Search American Musical Supply products" drives the real americanmusical.com pages in a browser, so it works whether or not americanmusical.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, color, in_stock, condition, price_max, price_min, payment_plan.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, redirected_to, total_results.

### Do I need to be logged in to americanmusical.com?

No. It only uses pages of americanmusical.com that are reachable without signing in.

### Does it change anything on americanmusical.com, or only read data?

It only reads. It looks things up on americanmusical.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanmusical.com/search-products
