# Search Cash Converters UK products

Automatically search Cash Converters UK products on cashconverters.co.uk. Search the second-hand items that Cash Converters UK sells online, by free text, with its sort and its "Is on sale" filter. Returns one page of results (24 a page): query, page, total_results, has_next_page, currency (GBP) and items (id, url, name, price, list_price (the "was" price the card strikes through), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, as the product page draws them; null when not graded), shipping_price, delivery (the card's postage line, such as "+ £3.99 Postage" or "Free Postage"), ships_to, category, brand, store (the store that holds the item)). Every item is a single used item, so rating and review_count are always null. An empty list means the site found no match. Postage is one UK-wide price per item: the site has no postcode or country picker.

- Site: cashconverters.co.uk
- Address: `reduck/cashconverters.co.uk/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 items a page.
- `sort` (string, optional): Sort order: default (best match), newest (newest listed), price (low to high), price,desc (high to low), name (A-Z), name,desc (Z-A), condition,desc (best condition first), markdown,desc (biggest markdown first).
- `on_sale` (boolean, optional): Keep only the items on sale (the site's "Is on sale" filter).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): GBP: the currency of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count of results the site gives for the search.

## FAQ

### What does "Search Cash Converters UK products" do?

Search the second-hand items that Cash Converters UK sells online, by free text, with its sort and its "Is on sale" filter. Returns one page of results (24 a page): query, page, total_results, has_next_page, currency (GBP) and items (id, url, name, price, list_price (the "was" price the card strikes through), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, as the product page draws them; null when not graded), shipping_price, delivery (the card's postage line, such as "+ £3.99 Postage" or "Free Postage"), ships_to, category, brand, store (the store that holds the item)). Every item is a single used item, so rating and review_count are always null. An empty list means the site found no match. Postage is one UK-wide price per item: the site has no postcode or country picker.

### How do I automatically search Cash Converters UK products on cashconverters.co.uk?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/search-products

### Is there a cashconverters.co.uk API to search Cash Converters UK products?

You do not need one. "Search Cash Converters UK products" drives the real cashconverters.co.uk pages in a browser, so it works whether or not cashconverters.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, on_sale.

### What does it return?

It returns page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to cashconverters.co.uk?

No. It only uses pages of cashconverters.co.uk that are reachable without signing in.

### Does it change anything on cashconverters.co.uk, or only read data?

It only reads. It looks things up on cashconverters.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.co.uk/search-products
