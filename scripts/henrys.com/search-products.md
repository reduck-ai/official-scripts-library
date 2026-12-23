# Search Henry's products

Automatically search Henry's products on henrys.com. Search Henry's (henrys.com, Canada's camera store) by free-text query, with its sort orders and page size. Returns one page of results: query, page, total_results, currency (CAD) and items (id, sku, url, name, price, list_price, savings, badge, images, availability, store_availability, rating, review_count, condition, shipping_price, delivery). list_price is the struck-through regular price of a product on sale, null otherwise. availability is the card's online stock line ("In stock online", "Available to order"), store_availability its store line. rating and review_count come from the card's stars, null when nobody rated it. The cards show no delivery price or line, so shipping_price and delivery are null. A search with no match returns an empty list.

- Site: henrys.com
- Address: `reduck/henrys.com/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/henrys.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/henrys.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. Pages past total_results return an empty list.
- `sort` (string, optional): Sort order, as Henry's offers it: relevance, ProductName asc (name A to Z), ProductName desc (Z to A), CustomerContextualPrice asc (price low to high), CustomerContextualPrice desc (price high to low).
- `per_page` (integer, optional): Results per page, as Henry's offers it: 24, 36 or 48.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: CAD.
- `total_results` (integer | null, required): The number of products Henry's counts for this search.

## FAQ

### What does "Search Henry's products" do?

Search Henry's (henrys.com, Canada's camera store) by free-text query, with its sort orders and page size. Returns one page of results: query, page, total_results, currency (CAD) and items (id, sku, url, name, price, list_price, savings, badge, images, availability, store_availability, rating, review_count, condition, shipping_price, delivery). list_price is the struck-through regular price of a product on sale, null otherwise. availability is the card's online stock line ("In stock online", "Available to order"), store_availability its store line. rating and review_count come from the card's stars, null when nobody rated it. The cards show no delivery price or line, so shipping_price and delivery are null. A search with no match returns an empty list.

### How do I automatically search Henry's products on henrys.com?

Ask an AI agent connected to Reduck to run reduck/henrys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/search-products

### Is there a henrys.com API to search Henry's products?

You do not need one. "Search Henry's products" drives the real henrys.com pages in a browser, so it works whether or not henrys.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, per_page.

### What does it return?

It returns page, items, query, currency, total_results.

### Do I need to be logged in to henrys.com?

No. It only uses pages of henrys.com that are reachable without signing in.

### Does it change anything on henrys.com, or only read data?

It only reads. It looks things up on henrys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/henrys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/henrys.com/search-products
