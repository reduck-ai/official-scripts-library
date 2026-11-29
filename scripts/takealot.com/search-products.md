# Search Takealot products

Automatically search Takealot products on takealot.com. Search Takealot (takealot.com, South Africa) by free-text query, with Takealot's sort order, a price range in rand and a brand filter. Returns one page of up to 36 results: query, total_results, next_cursor and items (product_id, title, subtitle, brand, url, price, price_max, list_price, currency, rating, review_count, image_url, availability, stock_status). Prices are in South African rand; price is the lowest price the card asks, price_max the highest when the product has options at several prices, list_price the struck-through price. To get the next page, pass next_cursor back as cursor; next_cursor is null on the last page. Sponsored products that Takealot shows beside the results are not included. Other Takealot filters (category, deals, rating, availability) are not offered.

- Site: takealot.com
- Address: `reduck/takealot.com/search-products`
- Updated: 2026-11-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/takealot.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/takealot.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `sort` (string, optional): Sort order: relevance (Takealot's default), price_asc, price_desc, rating (top rated first), newest.
- `brand` (string, optional): Brand name as Takealot writes it, for example the brand of a Search Takealot products result ("Russell Hobbs").
- `cursor` (string, optional): The next_cursor of the previous page, to get the page after it. Give the same query, sort and filters.
- `price_max` (integer, optional): Maximum price in rand. Give it with price_min.
- `price_min` (integer, optional): Minimum price in rand. Give it with price_max.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `next_cursor` (string | null, required): Pass it as cursor to get the next page; null on the last page.
- `total_results` (integer | null, required): Number of matching products Takealot reports.

## FAQ

### What does "Search Takealot products" do?

Search Takealot (takealot.com, South Africa) by free-text query, with Takealot's sort order, a price range in rand and a brand filter. Returns one page of up to 36 results: query, total_results, next_cursor and items (product_id, title, subtitle, brand, url, price, price_max, list_price, currency, rating, review_count, image_url, availability, stock_status). Prices are in South African rand; price is the lowest price the card asks, price_max the highest when the product has options at several prices, list_price the struck-through price. To get the next page, pass next_cursor back as cursor; next_cursor is null on the last page. Sponsored products that Takealot shows beside the results are not included. Other Takealot filters (category, deals, rating, availability) are not offered.

### How do I automatically search Takealot products on takealot.com?

Ask an AI agent connected to Reduck to run reduck/takealot.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/takealot.com/search-products

### Is there a takealot.com API to search Takealot products?

You do not need one. "Search Takealot products" drives the real takealot.com pages in a browser, so it works whether or not takealot.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, brand, cursor, price_max, price_min.

### What does it return?

It returns url, items, query, next_cursor, total_results.

### Do I need to be logged in to takealot.com?

No. It only uses pages of takealot.com that are reachable without signing in.

### Does it change anything on takealot.com, or only read data?

It only reads. It looks things up on takealot.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/takealot.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/takealot.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/takealot.com/search-products
