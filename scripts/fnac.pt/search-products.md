# Search Fnac Portugal products

Automatically search Fnac Portugal products on fnac.pt. Search Fnac Portugal (fnac.pt) by free-text query or barcode, with Fnac's own sort order and filters (seller, condition, brand and the product's attributes). Returns one page of 20 results: the total result and page counts, has_next_page, the items (id, name, url, price, member price, price before a discount, rating, review count, picture, brand, seller, availability as the card writes it, delivery line and its price, condition of a Marketplace offer, badges), and the filters the page offers for this search, each value with the id to pass back in filters. Prices are in euros. On a card with a price for holders of the Fnac card, price is the standard price and member_price the card holder's. Results include Marketplace sellers. When Fnac answers a search with a department or list page, the items are what that page sells. A search with no match gives an empty items list. Fnac's delivery line names no place, so ships_to is null. Texts are in Portuguese. Pass an item's id or url to Get Fnac Portugal product; the url keeps the seller the card shows.

- Site: fnac.pt
- Address: `reduck/fnac.pt/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.pt/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page and total_pages say when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price_asc, price_desc, best_sellers, rating (customer rating).
- `filters` (array, optional): Filter ids from the filters of an earlier result for the same query, for example a brand or "1!206" (sold by Fnac.pt).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Fnac Portugal products" do?

Search Fnac Portugal (fnac.pt) by free-text query or barcode, with Fnac's own sort order and filters (seller, condition, brand and the product's attributes). Returns one page of 20 results: the total result and page counts, has_next_page, the items (id, name, url, price, member price, price before a discount, rating, review count, picture, brand, seller, availability as the card writes it, delivery line and its price, condition of a Marketplace offer, badges), and the filters the page offers for this search, each value with the id to pass back in filters. Prices are in euros. On a card with a price for holders of the Fnac card, price is the standard price and member_price the card holder's. Results include Marketplace sellers. When Fnac answers a search with a department or list page, the items are what that page sells. A search with no match gives an empty items list. Fnac's delivery line names no place, so ships_to is null. Texts are in Portuguese. Pass an item's id or url to Get Fnac Portugal product; the url keeps the seller the card shows.

### How do I automatically search Fnac Portugal products on fnac.pt?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/search-products

### Is there a fnac.pt API to search Fnac Portugal products?

You do not need one. "Search Fnac Portugal products" drives the real fnac.pt pages in a browser, so it works whether or not fnac.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, currency, total_pages, has_next_page, total_results, applied_filters.

### Do I need to be logged in to fnac.pt?

No. It only uses pages of fnac.pt that are reachable without signing in.

### Does it change anything on fnac.pt, or only read data?

It only reads. It looks things up on fnac.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.pt/search-products
