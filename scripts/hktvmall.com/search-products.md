# Search HKTVmall products

Automatically search HKTVmall products on hktvmall.com. Search HKTVmall (Hong Kong) by free-text query, with the site's sort orders, one page of 60 results at a time. Returns the total count, has_next_page, the currency (HKD) and each result's product code (the id that Get HKTVmall product takes), name, URL, picture, price, price before the discount, the price label the card shows (for example "Reference Price" for an item sold on the brand's own website), store, brand, rating and review count, units sold, stock status, delivery mode, packing spec and promotion. An empty list means HKTVmall found nothing for the query.

- Site: hktvmall.com
- Address: `reduck/hktvmall.com/search-products`
- Updated: 2026-12-19 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hktvmall.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/search-products
```

## Input

- `query` (string, required): Free-text search query, in English or Chinese.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order as the site offers it: relevance (overall score, the default), newest (new arrivals), sales (sales volume, high to low), price-asc, price-desc, rating (high to low).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required): HKD: every price of the store is in Hong Kong dollars.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search HKTVmall products" do?

Search HKTVmall (Hong Kong) by free-text query, with the site's sort orders, one page of 60 results at a time. Returns the total count, has_next_page, the currency (HKD) and each result's product code (the id that Get HKTVmall product takes), name, URL, picture, price, price before the discount, the price label the card shows (for example "Reference Price" for an item sold on the brand's own website), store, brand, rating and review count, units sold, stock status, delivery mode, packing spec and promotion. An empty list means HKTVmall found nothing for the query.

### How do I automatically search HKTVmall products on hktvmall.com?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/search-products

### Is there a hktvmall.com API to search HKTVmall products?

You do not need one. "Search HKTVmall products" drives the real hktvmall.com pages in a browser, so it works whether or not hktvmall.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to hktvmall.com?

No. It only uses pages of hktvmall.com that are reachable without signing in.

### Does it change anything on hktvmall.com, or only read data?

It only reads. It looks things up on hktvmall.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hktvmall.com/search-products
