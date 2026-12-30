# Search Boot Barn products

Automatically search Boot Barn products on bootbarn.com. Search bootbarn.com (US) by free text, with Boot Barn's own sort orders and the filters of its left column (size, gender, category, brand, toe, style, color, heel…) and a price range. Returns one page of 24 results: each product's id, url, name, brand, price, the original price and the savings label when it is marked down, its promotion line, the coupon to earn (for example "2 for $88"), badges (for example Exclusive or Big & Tall), number of colors and picture. Pass country to search as a shopper in another country: prices then come in the currency Boot Barn uses for it, and ships_to names the country; a country it does not deliver to fails with an error that says so. Also returns the total count, the filters available for this search with their values and counts (pass them back in refinements), and the sort orders. Delivery, stock and ratings are not on the search cards and come back null: Get Boot Barn product gives them. Boot Barn answers a query it does not know with its closest matches rather than an empty list; a query that names a category or a brand can open that listing, whose products are returned. A page past the last one returns no items.

- Site: bootbarn.com
- Address: `reduck/bootbarn.com/search-products`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bootbarn.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/search-products
```

## Input

- `query` (string, required): Free text, as typed in Boot Barn's search box.
- `page` (integer, optional)
- `sort` (string, optional): A sort id from sorts: Featured, best-sellers, newest, price-low-to-high, price-high-to-low.
- `country` (string, optional): Country code to deliver to (CA, GB, NL). Prices then come in the currency Boot Barn uses for it. Default: the United States.
- `maxPrice` (number, optional)
- `minPrice` (number, optional)
- `refinements` (object, optional): Filters by filter id (from filters, e.g. brand, size, color-map, ref-gender), each with one or more values as listed there.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `heading` (string | null, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Boot Barn products" do?

Search bootbarn.com (US) by free text, with Boot Barn's own sort orders and the filters of its left column (size, gender, category, brand, toe, style, color, heel…) and a price range. Returns one page of 24 results: each product's id, url, name, brand, price, the original price and the savings label when it is marked down, its promotion line, the coupon to earn (for example "2 for $88"), badges (for example Exclusive or Big & Tall), number of colors and picture. Pass country to search as a shopper in another country: prices then come in the currency Boot Barn uses for it, and ships_to names the country; a country it does not deliver to fails with an error that says so. Also returns the total count, the filters available for this search with their values and counts (pass them back in refinements), and the sort orders. Delivery, stock and ratings are not on the search cards and come back null: Get Boot Barn product gives them. Boot Barn answers a query it does not know with its closest matches rather than an empty list; a query that names a category or a brand can open that listing, whose products are returned. A page past the last one returns no items.

### How do I automatically search Boot Barn products on bootbarn.com?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/search-products

### Is there a bootbarn.com API to search Boot Barn products?

You do not need one. "Search Boot Barn products" drives the real bootbarn.com pages in a browser, so it works whether or not bootbarn.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, maxPrice, minPrice, refinements.

### What does it return?

It returns url, page, items, query, sorts, filters, heading, currency, has_next_page, total_results.

### Do I need to be logged in to bootbarn.com?

No. It only uses pages of bootbarn.com that are reachable without signing in.

### Does it change anything on bootbarn.com, or only read data?

It only reads. It looks things up on bootbarn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bootbarn.com/search-products
