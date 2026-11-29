# Search Unieuro products

Automatically search Unieuro products on unieuro.it. Search Unieuro Italy (unieuro.it) by free-text query, with the site's sort orders (relevance, price up, price down), a price range and the filters of its filter panel (brand, category, availability, promotion, colour and the product's own attributes). Returns one page of 20 products: product code, title, link, brand, barcode number, price, suggested price and previous price in euros, discount, rating, review count, image and stock status, plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. A query with no match returns an empty list. Texts are in Italian. Unieuro sells every product itself, so no seller is returned.

- Site: unieuro.it
- Address: `reduck/unieuro.it/search-products`
- Updated: 2026-11-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/unieuro.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/unieuro.it/search-products
```

## Input

- `query` (string, required): Free-text search query, in Italian or any word the shop knows.
- `page` (integer, optional): Result page, 20 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price_asc or price_desc. These are the orders the site offers.
- `filters` (array, optional): Filters, each as field:value exactly as the filter of a value in facets gives it, for example "manufacturerName:Apple", "coloreProdotto:Nero" or "facetAvailability:Disponibili". Values of one field are alternatives; different fields all apply.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required): The page that gave the results.
- `page` (integer, required)
- `items` (array, required): Products of this page in the site's order.
- `query` (string, required)
- `facets` (array, required): The filter values the site offers for this search, with the filter string to pass back in filters. Price is the price_min and price_max arguments.
- `page_count` (integer | null, required)
- `redirect_url` (string | null, required): Set when Unieuro opened another page than its search results for this query. Null for a normal search.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Unieuro products" do?

Search Unieuro Italy (unieuro.it) by free-text query, with the site's sort orders (relevance, price up, price down), a price range and the filters of its filter panel (brand, category, availability, promotion, colour and the product's own attributes). Returns one page of 20 products: product code, title, link, brand, barcode number, price, suggested price and previous price in euros, discount, rating, review count, image and stock status, plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. A query with no match returns an empty list. Texts are in Italian. Unieuro sells every product itself, so no seller is returned.

### How do I automatically search Unieuro products on unieuro.it?

Ask an AI agent connected to Reduck to run reduck/unieuro.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/unieuro.it/search-products

### Is there a unieuro.it API to search Unieuro products?

You do not need one. "Search Unieuro products" drives the real unieuro.it pages in a browser, so it works whether or not unieuro.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, page_count, redirect_url, has_next_page, total_results.

### Do I need to be logged in to unieuro.it?

No. It only uses pages of unieuro.it that are reachable without signing in.

### Does it change anything on unieuro.it, or only read data?

It only reads. It looks things up on unieuro.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/unieuro.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/unieuro.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/unieuro.it/search-products
