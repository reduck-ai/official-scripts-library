# Search Power.fi products

Automatically search Power.fi products on power.fi. Search the Finnish electronics shop Power.fi by free text, in the site's default order. Returns one page of 36 products: product id, name, URL, brand, category, price and the earlier price of a product on offer with the site's sentence about it, picture, the card's web stock line, rating, review count, badges and energy class, with total_results and has_next_page. Prices are in euros. A search with no match returns an empty list.

- Site: power.fi
- Address: `reduck/power.fi/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/power.fi/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/power.fi/search-products
```

## Input

- `query` (string, required): Free-text search query, in Finnish or by product name.
- `page` (integer, optional): Result page, 36 products each. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: the currency of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Power.fi products" do?

Search the Finnish electronics shop Power.fi by free text, in the site's default order. Returns one page of 36 products: product id, name, URL, brand, category, price and the earlier price of a product on offer with the site's sentence about it, picture, the card's web stock line, rating, review count, badges and energy class, with total_results and has_next_page. Prices are in euros. A search with no match returns an empty list.

### How do I automatically search Power.fi products on power.fi?

Ask an AI agent connected to Reduck to run reduck/power.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/search-products

### Is there a power.fi API to search Power.fi products?

You do not need one. "Search Power.fi products" drives the real power.fi pages in a browser, so it works whether or not power.fi offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to power.fi?

No. It only uses pages of power.fi that are reachable without signing in.

### Does it change anything on power.fi, or only read data?

It only reads. It looks things up on power.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/power.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/power.fi/search-products
