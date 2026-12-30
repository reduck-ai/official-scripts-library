# Search Brilliant Earth products

Automatically search Brilliant Earth products on brilliantearth.com. Search Brilliant Earth by free-text query, with the site's sort orders and paging (60 results a page). Returns query, page, total_results, has_next_page, currency and items: each product's name, URL, SKU, price, badge, pictures and its metal variants with their link and, where the site gives it, their price. Prices are in US dollars for the United States; pass country for the prices of another one, in its currency. A country the shop does not serve is refused. A search that the site answers with a category page (for example "engagement ring" opens the engagement rings page) returns the products that page shows first, with redirect_url set to that page. Rating, stock and delivery are not on the search results: they are null. An empty list means the site found nothing.

- Site: brilliantearth.com
- Address: `reduck/brilliantearth.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brilliantearth.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order offered by the site: relevance, best_sellers, price_asc (low to high), price_desc (high to low).
- `country` (string, optional): The country to ship to, as a two-letter code (NL, CA, GB), as the site's country picker takes it: prices are then in that country's currency.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): Null when there is no item to price.
- `has_next_page` (boolean, required)
- `redirect_url` (string | null, optional): The category page the site opened instead of search results, when it did.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Brilliant Earth products" do?

Search Brilliant Earth by free-text query, with the site's sort orders and paging (60 results a page). Returns query, page, total_results, has_next_page, currency and items: each product's name, URL, SKU, price, badge, pictures and its metal variants with their link and, where the site gives it, their price. Prices are in US dollars for the United States; pass country for the prices of another one, in its currency. A country the shop does not serve is refused. A search that the site answers with a category page (for example "engagement ring" opens the engagement rings page) returns the products that page shows first, with redirect_url set to that page. Rating, stock and delivery are not on the search results: they are null. An empty list means the site found nothing.

### How do I automatically search Brilliant Earth products on brilliantearth.com?

Ask an AI agent connected to Reduck to run reduck/brilliantearth.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/search-products

### Is there a brilliantearth.com API to search Brilliant Earth products?

You do not need one. "Search Brilliant Earth products" drives the real brilliantearth.com pages in a browser, so it works whether or not brilliantearth.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns page, items, query, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to brilliantearth.com?

No. It only uses pages of brilliantearth.com that are reachable without signing in.

### Does it change anything on brilliantearth.com, or only read data?

It only reads. It looks things up on brilliantearth.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brilliantearth.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brilliantearth.com/search-products
