# Search Framework US marketplace products

Automatically search Framework US marketplace products on frame.work. Search the products of the Framework US store (frame.work marketplace) by free-text query, with the marketplace's own filters (outlet type, compatibility, brand, availability, pre-order, price range) and sort. Returns the result count the site shows and up to `limit` products in page order, each with SKU, name, link, picture, USD price, price before discount when the card strikes one, stock status and the card's badges. complete is true when every result was read. A query with no match returns an empty items list and total_results 0. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

- Site: frame.work
- Address: `reduck/frame.work/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `sort` (string, optional): Sort order of the marketplace: featured (the site's default), price_low_to_high, price_high_to_low, newest.
- `brand` (array, optional): Keep only these brands, by the site's id, e.g. framework, cooler-master, western-digital, 8bitdo. An unknown id fails with the list of valid ones.
- `limit` (integer, optional): Maximum number of products to return.
- `outlet` (array, optional): Keep only these outlet types, as the site names them: "Last gen", "Factory seconds", "Refurbished".
- `preorder` (boolean, optional): true keeps only pre-order products, false only products available now. Omit for both.
- `max_price` (number, optional): Maximum price in US dollars.
- `min_price` (number, optional): Minimum price in US dollars.
- `availability` (array, optional): Keep only these stock states: in_stock, coming_soon, out_of_stock, unavailable (Register interest).
- `compatibility` (array, optional): Keep only products compatible with these Framework models, by the site's id, e.g. laptop13_amd_ryzen_ai300_series, laptop16_amd_ryzen_7040_series, laptop12_intel_core_13th_gen, desktop_amd_ryzen_ai_max300, chromebook, wireless-keyboard. An unknown id fails with the list of valid ones.

## Output

- `url` (string, required)
- `items` (array, required): The products in page order (the marketplace groups them by category). Empty when nothing matches.
- `query` (string, required)
- `complete` (boolean, required): True when every result of the search is in items; false when limit cut the list.
- `currency` (string, required): ISO 4217 code of the prices: USD on the US store.
- `total_results` (integer, required): The result count the marketplace shows for this search and these filters.

## FAQ

### What does "Search Framework US marketplace products" do?

Search the products of the Framework US store (frame.work marketplace) by free-text query, with the marketplace's own filters (outlet type, compatibility, brand, availability, pre-order, price range) and sort. Returns the result count the site shows and up to `limit` products in page order, each with SKU, name, link, picture, USD price, price before discount when the card strikes one, stock status and the card's badges. complete is true when every result was read. A query with no match returns an empty items list and total_results 0. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

### How do I automatically search Framework US marketplace products on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/search-products

### Is there a frame.work API to search Framework US marketplace products?

You do not need one. "Search Framework US marketplace products" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, brand, limit, outlet, preorder, max_price, min_price, availability, compatibility.

### What does it return?

It returns url, items, query, complete, currency, total_results.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It only reads. It looks things up on frame.work and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/search-products
