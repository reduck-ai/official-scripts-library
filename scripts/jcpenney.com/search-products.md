# Search JCPenney products

Automatically search JCPenney products on jcpenney.com. Search jcpenney.com by free-text query, with the site's sort orders, one page of up to 48 results at a time. Each result gives its id, name, URL, brand, price as the card shows it first (the price with code when a coupon applies), the highest price of its range, the price before the discount, the price type ("SALE PRICE"), the coupon code, the marketing label ("GOTTA HAVE IT PRICE!"), badges, rating, review count, colours and pictures. Returns total_results and has_next_page; an empty items list when nothing matches. Prices are in US dollars. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: jcpenney.com
- Address: `reduck/jcpenney.com/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jcpenney.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Best Match), NA (New Arrivals), BS (Best Sellers), RHL (Ratings High - Low), LPHL (Price High - Low), LPLH (Price Low - High).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search JCPenney products" do?

Search jcpenney.com by free-text query, with the site's sort orders, one page of up to 48 results at a time. Each result gives its id, name, URL, brand, price as the card shows it first (the price with code when a coupon applies), the highest price of its range, the price before the discount, the price type ("SALE PRICE"), the coupon code, the marketing label ("GOTTA HAVE IT PRICE!"), badges, rating, review count, colours and pictures. Returns total_results and has_next_page; an empty items list when nothing matches. Prices are in US dollars. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search JCPenney products on jcpenney.com?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/search-products

### Is there a jcpenney.com API to search JCPenney products?

You do not need one. "Search JCPenney products" drives the real jcpenney.com pages in a browser, so it works whether or not jcpenney.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to jcpenney.com?

No. It only uses pages of jcpenney.com that are reachable without signing in.

### Does it change anything on jcpenney.com, or only read data?

It only reads. It looks things up on jcpenney.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jcpenney.com/search-products
