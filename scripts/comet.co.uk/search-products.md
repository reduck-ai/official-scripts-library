# Search Comet products

Automatically search Comet products on comet.co.uk. Search Comet (comet.co.uk, the UK electricals and appliances marketplace) by free text, with its sort orders, price range and filters (category, brand, delivery time, colour and other features, rating, condition, Star Buys). Returns one page of up to 60 results: query, page, url, total (Comet stops counting at 600), has_next_page, currency (GBP), items and filters. Each item has id, url (which Get Comet product takes), listing_id, name, brand, category, price, list_price (the struck-through price), rating, review_count, condition ("Refurbished", null for a new offer), delivery with shipping_price (0 when the card says it is free), images, badges such as "Star Buy", and options_available when the product has other colours or sizes. filters lists what this search offers, each with the id to pass back in the filters input. Comet delivers in the United Kingdom and has no place to choose, so ships_to is null. A search with no exact match can list loosely related products. When Comet says it has no match, for example with filters that exclude everything or a page past the last one, items is empty and notice gives its words. A page past the 600 results that Comet serves is refused.

- Site: comet.co.uk
- Address: `reduck/comet.co.uk/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comet.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order offered by Comet: relevance (default), price-lowest, price-highest.
- `filters` (array, optional): Filters of Comet's left column, as the ids in filters of an earlier call for the same query, for example brand:142445 or condition:2. Several brands or features can be given together; the other groups take one. A filter that the page does not apply is refused.
- `price_max` (number, optional): Highest price, in pounds.
- `price_min` (number, optional): Lowest price, in pounds.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The count the page writes. Comet writes 600 for 600 results or more.
- `notice` (string | null, required): The page's words when it has no match, null otherwise.
- `filters` (array, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Comet products" do?

Search Comet (comet.co.uk, the UK electricals and appliances marketplace) by free text, with its sort orders, price range and filters (category, brand, delivery time, colour and other features, rating, condition, Star Buys). Returns one page of up to 60 results: query, page, url, total (Comet stops counting at 600), has_next_page, currency (GBP), items and filters. Each item has id, url (which Get Comet product takes), listing_id, name, brand, category, price, list_price (the struck-through price), rating, review_count, condition ("Refurbished", null for a new offer), delivery with shipping_price (0 when the card says it is free), images, badges such as "Star Buy", and options_available when the product has other colours or sizes. filters lists what this search offers, each with the id to pass back in the filters input. Comet delivers in the United Kingdom and has no place to choose, so ships_to is null. A search with no exact match can list loosely related products. When Comet says it has no match, for example with filters that exclude everything or a page past the last one, items is empty and notice gives its words. A page past the 600 results that Comet serves is refused.

### How do I automatically search Comet products on comet.co.uk?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/search-products

### Is there a comet.co.uk API to search Comet products?

You do not need one. "Search Comet products" drives the real comet.co.uk pages in a browser, so it works whether or not comet.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, notice, filters, currency, has_next_page.

### Do I need to be logged in to comet.co.uk?

No. It only uses pages of comet.co.uk that are reachable without signing in.

### Does it change anything on comet.co.uk, or only read data?

It only reads. It looks things up on comet.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comet.co.uk/search-products
