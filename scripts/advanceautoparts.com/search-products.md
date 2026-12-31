# Search Advance Auto Parts products

Automatically search Advance Auto Parts products on advanceautoparts.com. Search Advance Auto Parts (advanceautoparts.com) by keyword or part number, for a delivery ZIP code in the US. Returns one page of 18 results in the order the site shows them, with the total count, the number of pages, the filters the site shows with their counts, and for each product its id, link, name with brand, part number, category, pictures, price and the price before a sale in US dollars, the site's promo code when it works on the product, the pickup and delivery options with their cost, rating, review count and core charge. zipCode sets the place to deliver to and the nearest store for pickup; ships_to is the ZIP code the page names. A ZIP code that does not exist is refused with an error. When the query is a general term, the site shows a category instead, and category says which. When the site sends the query to another search term, searched_phrase says which. When the query is a part number, the site lists interchangeable parts, marked interchangeable. A page past the last one is refused with an error.

- Site: advanceautoparts.com
- Address: `reduck/advanceautoparts.com/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/advanceautoparts.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/search-products
```

## Input

- `query` (string, required): Keyword or part number, for example "brake pads" or "PH7317".
- `page` (integer, optional): Result page, 18 results each. total_pages in the result says how far the site goes.
- `zipCode` (string, optional): US ZIP code to deliver to. It also picks the nearest store for pickup.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `total_results` (integer, required)
- `category` (object | null, optional): The category the site shows for this term, or null when it shows search results.
- `currency` (string, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `searched_phrase` (string | null, optional)

## FAQ

### What does "Search Advance Auto Parts products" do?

Search Advance Auto Parts (advanceautoparts.com) by keyword or part number, for a delivery ZIP code in the US. Returns one page of 18 results in the order the site shows them, with the total count, the number of pages, the filters the site shows with their counts, and for each product its id, link, name with brand, part number, category, pictures, price and the price before a sale in US dollars, the site's promo code when it works on the product, the pickup and delivery options with their cost, rating, review count and core charge. zipCode sets the place to deliver to and the nearest store for pickup; ships_to is the ZIP code the page names. A ZIP code that does not exist is refused with an error. When the query is a general term, the site shows a category instead, and category says which. When the site sends the query to another search term, searched_phrase says which. When the query is a part number, the site lists interchangeable parts, marked interchangeable. A page past the last one is refused with an error.

### How do I automatically search Advance Auto Parts products on advanceautoparts.com?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/search-products

### Is there a advanceautoparts.com API to search Advance Auto Parts products?

You do not need one. "Search Advance Auto Parts products" drives the real advanceautoparts.com pages in a browser, so it works whether or not advanceautoparts.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, facets, category, currency, total_pages, has_next_page, total_results, searched_phrase.

### Do I need to be logged in to advanceautoparts.com?

No. It only uses pages of advanceautoparts.com that are reachable without signing in.

### Does it change anything on advanceautoparts.com, or only read data?

It only reads. It looks things up on advanceautoparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/advanceautoparts.com/search-products
