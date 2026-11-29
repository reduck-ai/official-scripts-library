# Search Trendyol products

Automatically search Trendyol products on trendyol.com. Search Trendyol Turkey (trendyol.com) by free-text query, with Trendyol's sort order, price range, brand and category filters. Returns one page of up to 36 results: query, page, total_results, has_next_page and items (product_id, title, brand, url, price, list_price, currency, rating, review_count, image_url, category, seller_id, free_shipping, sponsored). Prices are in Turkish lira from the Turkish storefront, whatever the country of the browser; price is the price after the basket discount the card shows, list_price the struck-through price. Sponsored results are included and marked. When nothing matches exactly, Trendyol can return a few loosely related products instead of an empty list. has_next_page is false on the last page. Other Trendyol filters (color, seller type, delivery speed, campaigns) are not offered.

- Site: trendyol.com
- Address: `reduck/trendyol.com/search-products`
- Updated: 2026-11-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trendyol.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trendyol.com/search-products
```

## Input

- `query` (string, required): Free-text search query, in Turkish or English.
- `page` (integer, optional): Result page, 36 results a page.
- `sort` (string, optional): Sort order: recommended (Trendyol's default), price_asc, price_desc, newest, best_selling, most_favourited, most_reviewed.
- `brand_ids` (array, optional): Trendyol brand ids, as in the brand_id of a Search Trendyol products result or of Get Trendyol product. Several ids are alternatives.
- `price_max` (number, optional): Maximum price in Turkish lira.
- `price_min` (number, optional): Minimum price in Turkish lira.
- `category_ids` (array, optional): Trendyol category ids, as in the category_path ids of Get Trendyol product or the number after -x-c in a trendyol.com category link. Several ids are alternatives.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of matching products Trendyol reports. Trendyol caps it at 100000.

## FAQ

### What does "Search Trendyol products" do?

Search Trendyol Turkey (trendyol.com) by free-text query, with Trendyol's sort order, price range, brand and category filters. Returns one page of up to 36 results: query, page, total_results, has_next_page and items (product_id, title, brand, url, price, list_price, currency, rating, review_count, image_url, category, seller_id, free_shipping, sponsored). Prices are in Turkish lira from the Turkish storefront, whatever the country of the browser; price is the price after the basket discount the card shows, list_price the struck-through price. Sponsored results are included and marked. When nothing matches exactly, Trendyol can return a few loosely related products instead of an empty list. has_next_page is false on the last page. Other Trendyol filters (color, seller type, delivery speed, campaigns) are not offered.

### How do I automatically search Trendyol products on trendyol.com?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/search-products

### Is there a trendyol.com API to search Trendyol products?

You do not need one. "Search Trendyol products" drives the real trendyol.com pages in a browser, so it works whether or not trendyol.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand_ids, price_max, price_min, category_ids.

### What does it return?

It returns url, page, items, query, has_next_page, total_results.

### Do I need to be logged in to trendyol.com?

No. It only uses pages of trendyol.com that are reachable without signing in.

### Does it change anything on trendyol.com, or only read data?

It only reads. It looks things up on trendyol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trendyol.com/search-products
