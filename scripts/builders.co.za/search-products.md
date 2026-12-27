# Search Builders South Africa products

Automatically search Builders South Africa products on builders.co.za. Search Builders (builders.co.za), the South African home improvement and hardware retailer, by free text, with the site's own sort orders, price range and filters (brand, category, product type, promotions). Returns one page of results: total_results, has_next_page, the filters the search offers, and items with id, URL (for get-product), name, brand, price in rand, list_price before a reduction, pictures, rating, review count, and the labels of the card: Delivery, Pickup or Out of stock. For some words, such as drill, the site opens a category page instead of results: the items are then the products of that page, and category_url gives it. When the site opens a department page that lists no product, the items are those of the search. Products out of stock are left out unless the filter include_oos:true is given. zipCode sets the postal code of the shopper, else Strubensvalley, 1724, the site's default, and ships_to names the place: stock and some prices depend on it. A card shows no delivery date or price, which get-product gives. A search with no match returns an empty list.

- Site: builders.co.za
- Address: `reduck/builders.co.za/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/builders.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/builders.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Best Match, the default), price_asc or price_desc.
- `limit` (integer, optional): Results a page.
- `filters` (array, optional): Filters as code:value, taken from filters of the same search, for example 200:Bosch for the brand Bosch. Values of one code are alternatives; different codes all apply.
- `zipCode` (string, optional): A South African postal code to deliver to, for example 8001. Without it, 1724 (Strubensvalley, Roodepoort).
- `price_max` (number, optional): Maximum price, in rand.
- `price_min` (number, optional): Minimum price, in rand.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters this search offers, with up to 40 values each.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `category_url` (string | null, optional): The page that the site opens for this search instead of results. Null when it shows results.
- `corrected_query` (string | null, optional): The words the site searched for instead, when it corrects the spelling.

## FAQ

### What does "Search Builders South Africa products" do?

Search Builders (builders.co.za), the South African home improvement and hardware retailer, by free text, with the site's own sort orders, price range and filters (brand, category, product type, promotions). Returns one page of results: total_results, has_next_page, the filters the search offers, and items with id, URL (for get-product), name, brand, price in rand, list_price before a reduction, pictures, rating, review count, and the labels of the card: Delivery, Pickup or Out of stock. For some words, such as drill, the site opens a category page instead of results: the items are then the products of that page, and category_url gives it. When the site opens a department page that lists no product, the items are those of the search. Products out of stock are left out unless the filter include_oos:true is given. zipCode sets the postal code of the shopper, else Strubensvalley, 1724, the site's default, and ships_to names the place: stock and some prices depend on it. A card shows no delivery date or price, which get-product gives. A search with no match returns an empty list.

### How do I automatically search Builders South Africa products on builders.co.za?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/search-products

### Is there a builders.co.za API to search Builders South Africa products?

You do not need one. "Search Builders South Africa products" drives the real builders.co.za pages in a browser, so it works whether or not builders.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, category_url, has_next_page, total_results, corrected_query.

### Do I need to be logged in to builders.co.za?

No. It only uses pages of builders.co.za that are reachable without signing in.

### Does it change anything on builders.co.za, or only read data?

It only reads. It looks things up on builders.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/builders.co.za/search-products
