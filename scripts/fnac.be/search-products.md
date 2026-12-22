# Search Fnac Belgium products

Automatically search Fnac Belgium products on fnac.be. Search Fnac Belgium (fnac.be, its French-language store) by free-text query, with Fnac's own sort order and filters (price band, brand, sold by Fnac.be and the product's attributes). Returns one page of 20 results: the total result and page counts, has_next_page, the items (id, name, url, price, member_price, list_price, rating, review_count, images, brand, seller, seller_type, availability as the card writes it, the card's delivery line and its price in shipping_price, the condition the card shows for a Marketplace offer, Fnac's condition code, badges, and the number of other offers shown under the card), and the filters the page offers for this search, each value with the id to pass back in filters. Prices are in euros. On a card with a Fnac member price, price is the standard price and member_price the member price. Results include marketplace sellers. A search with no match gives an empty items list with total_results 0. Pass an id to Get Fnac Belgium product.

- Site: fnac.be
- Address: `reduck/fnac.be/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.be/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page and total_pages say when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price_asc, price_desc, best_sellers, rating (customer rating).
- `filters` (array, optional): Filter ids from the filters of an earlier result for the same query, for example a price band, a brand or "1!13" (sold by Fnac.be). Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): EUR.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Fnac Belgium products" do?

Search Fnac Belgium (fnac.be, its French-language store) by free-text query, with Fnac's own sort order and filters (price band, brand, sold by Fnac.be and the product's attributes). Returns one page of 20 results: the total result and page counts, has_next_page, the items (id, name, url, price, member_price, list_price, rating, review_count, images, brand, seller, seller_type, availability as the card writes it, the card's delivery line and its price in shipping_price, the condition the card shows for a Marketplace offer, Fnac's condition code, badges, and the number of other offers shown under the card), and the filters the page offers for this search, each value with the id to pass back in filters. Prices are in euros. On a card with a Fnac member price, price is the standard price and member_price the member price. Results include marketplace sellers. A search with no match gives an empty items list with total_results 0. Pass an id to Get Fnac Belgium product.

### How do I automatically search Fnac Belgium products on fnac.be?

Ask an AI agent connected to Reduck to run reduck/fnac.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/search-products

### Is there a fnac.be API to search Fnac Belgium products?

You do not need one. "Search Fnac Belgium products" drives the real fnac.be pages in a browser, so it works whether or not fnac.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, currency, total_pages, has_next_page, total_results, applied_filters.

### Do I need to be logged in to fnac.be?

No. It only uses pages of fnac.be that are reachable without signing in.

### Does it change anything on fnac.be, or only read data?

It only reads. It looks things up on fnac.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.be/search-products
