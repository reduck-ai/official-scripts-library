# Search Expert products

Automatically search Expert products on expert.it. Search the expert.it store (Italy) by free text, with the site's sort orders, its left-column filters (category, brand, availability and the product's attributes, as KEY=VALUE from filters) and a price range. Returns one page of 24 results: query, page, url, total_results, has_next_page, currency (EUR), filters and items (code, url, name, price, list_price with its label and the discount badge, rating, images, badges, short_description, purchase_mode). A card shows no stock, delivery or review count: availability, delivery and shipping_price are null here, and Get Expert product gives them. A search with no match returns an empty list. A search that names one product can open that product's page: the result then holds that product.

- Site: expert.it
- Address: `reduck/expert.it/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.it/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: SCORE (relevance, the site's default), PRICE_ASC, PRICE_DESC, RATING_DESC, RATING_ASC.
- `filters` (array, optional): Filters as KEY=VALUE, taken from filters of an earlier result for the same query, for example TAX_BRA=APPL (a brand) or AVA=1 (available for home delivery).
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of the page's left column for this search, each option with the KEY=VALUE that filters takes.
- `currency` (string, required): EUR: expert.it shows every price in euros.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows ("47 prodotti trovati").

## FAQ

### What does "Search Expert products" do?

Search the expert.it store (Italy) by free text, with the site's sort orders, its left-column filters (category, brand, availability and the product's attributes, as KEY=VALUE from filters) and a price range. Returns one page of 24 results: query, page, url, total_results, has_next_page, currency (EUR), filters and items (code, url, name, price, list_price with its label and the discount badge, rating, images, badges, short_description, purchase_mode). A card shows no stock, delivery or review count: availability, delivery and shipping_price are null here, and Get Expert product gives them. A search with no match returns an empty list. A search that names one product can open that product's page: the result then holds that product.

### How do I automatically search Expert products on expert.it?

Ask an AI agent connected to Reduck to run reduck/expert.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/search-products

### Is there a expert.it API to search Expert products?

You do not need one. "Search Expert products" drives the real expert.it pages in a browser, so it works whether or not expert.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to expert.it?

No. It only uses pages of expert.it that are reachable without signing in.

### Does it change anything on expert.it, or only read data?

It only reads. It looks things up on expert.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.it/search-products
