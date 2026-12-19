# Search Acoustic Sounds products

Automatically search Acoustic Sounds products on acousticsounds.com. Search the Acoustic Sounds store (records, SACDs, CDs, audio equipment) by free text, with its sort order, page size and filters by category, availability and label. Returns one page of results with the total count: each product's id, URL, name, catalogue number, category (format), label, price in US dollars, original price when it is reduced, availability, condition for preowned or damaged items, and picture. An empty list means the store found nothing. Pass page to read the next page; has_next_page says when to stop. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: acousticsounds.com
- Address: `reduck/acousticsounds.com/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acousticsounds.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example an artist, a title or a brand.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: rank_i asc (top sellers, the store's default), score desc (relevance), price_d asc and price_d desc (lowest and highest price), titlename_s asc and desc (title A-Z, Z-A), artist_s asc and desc (artist A-Z, Z-A), preownedbinmodified2_dt desc (latest added).
- `label_id` (integer, optional): Keep one record label, by the id in the link of a label (for example 507 for Analogue Productions).
- `per_page` (integer, optional): Results per page, as the store offers them.
- `category_id` (integer, optional): Keep one category, by the id in the link of a category of the store's menus (for example 5 for vinyl, 4 for SACDs, 170 for vinyl LPs with a damaged cover).
- `availability` (string, optional): Keep one availability, as the store's refine panel names it, for example InStock or LimitedStock.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): USD: the store sells in US dollars.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the store gives for this search. Null when it found nothing.

## FAQ

### What does "Search Acoustic Sounds products" do?

Search the Acoustic Sounds store (records, SACDs, CDs, audio equipment) by free text, with its sort order, page size and filters by category, availability and label. Returns one page of results with the total count: each product's id, URL, name, catalogue number, category (format), label, price in US dollars, original price when it is reduced, availability, condition for preowned or damaged items, and picture. An empty list means the store found nothing. Pass page to read the next page; has_next_page says when to stop. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Acoustic Sounds products on acousticsounds.com?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/search-products

### Is there a acousticsounds.com API to search Acoustic Sounds products?

You do not need one. "Search Acoustic Sounds products" drives the real acousticsounds.com pages in a browser, so it works whether or not acousticsounds.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, label_id, per_page, category_id, availability.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to acousticsounds.com?

No. It only uses pages of acousticsounds.com that are reachable without signing in.

### Does it change anything on acousticsounds.com, or only read data?

It only reads. It looks things up on acousticsounds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acousticsounds.com/search-products
