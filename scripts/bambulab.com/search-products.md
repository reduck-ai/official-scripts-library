# Search Bambu Lab store products

Automatically search Bambu Lab store products on bambulab.com. Search the Bambu Lab US store (us.store.bambulab.com) by free text, 24 results a page, sorted by relevance or by price. Each result gives its id and URL (which Get Bambu Lab store product takes), name, price in US dollars, whether the card shows "From", the struck-through price with its label (for example "Typical Price"), the card's badges (for example "Flash Sale", "New"), its pictures and its stock line. During a bulk sale most filament cards show only the price of each when buying many: coupon ("$9.74 USD after bulk sale") and bulk_price give it, and price is null, as the card does not say what one costs; Get Bambu Lab store product does. The search cards show no rating, delivery or shipping place: those fields are null. total is the store's count of results; has_next_page is false on the last page. A search with no match returns an empty list. corrected_query is the query the store searched instead, when it corrected the spelling.

- Site: bambulab.com
- Address: `reduck/bambulab.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bambulab.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bambulab.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "pla basic" or "A1 mini".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order the store offers: relevance (default), price-ascending (low to high), price-descending (high to low).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `corrected_query` (string | null, optional)

## FAQ

### What does "Search Bambu Lab store products" do?

Search the Bambu Lab US store (us.store.bambulab.com) by free text, 24 results a page, sorted by relevance or by price. Each result gives its id and URL (which Get Bambu Lab store product takes), name, price in US dollars, whether the card shows "From", the struck-through price with its label (for example "Typical Price"), the card's badges (for example "Flash Sale", "New"), its pictures and its stock line. During a bulk sale most filament cards show only the price of each when buying many: coupon ("$9.74 USD after bulk sale") and bulk_price give it, and price is null, as the card does not say what one costs; Get Bambu Lab store product does. The search cards show no rating, delivery or shipping place: those fields are null. total is the store's count of results; has_next_page is false on the last page. A search with no match returns an empty list. corrected_query is the query the store searched instead, when it corrected the spelling.

### How do I automatically search Bambu Lab store products on bambulab.com?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/search-products

### Is there a bambulab.com API to search Bambu Lab store products?

You do not need one. "Search Bambu Lab store products" drives the real bambulab.com pages in a browser, so it works whether or not bambulab.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page, corrected_query.

### Do I need to be logged in to bambulab.com?

No. It only uses pages of bambulab.com that are reachable without signing in.

### Does it change anything on bambulab.com, or only read data?

It only reads. It looks things up on bambulab.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bambulab.com/search-products
