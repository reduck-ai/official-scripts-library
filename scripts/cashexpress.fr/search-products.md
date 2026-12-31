# Search Cash Express products

Automatically search Cash Express products on cashexpress.fr. Search cashexpress.fr, the French second-hand chain, by free text. Returns one page of results (up to 60) in the site's order, newest arrivals first: each product with its URL, id (for get-product), name, brand, price in euros as the card shows it (the cheapest offer of the product), the picture, and the card's badges. Cards show no stock, rating, condition or delivery: those fields are null; get-product has them. An empty items list means the site found nothing. Use page for the next pages; has_next_page is false when a page holds fewer than 60 results.

- Site: cashexpress.fr
- Address: `reduck/cashexpress.fr/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashexpress.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "iphone 13".
- `page` (integer, optional): Result page, 60 results a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Cash Express products" do?

Search cashexpress.fr, the French second-hand chain, by free text. Returns one page of results (up to 60) in the site's order, newest arrivals first: each product with its URL, id (for get-product), name, brand, price in euros as the card shows it (the cheapest offer of the product), the picture, and the card's badges. Cards show no stock, rating, condition or delivery: those fields are null; get-product has them. An empty items list means the site found nothing. Use page for the next pages; has_next_page is false when a page holds fewer than 60 results.

### How do I automatically search Cash Express products on cashexpress.fr?

Ask an AI agent connected to Reduck to run reduck/cashexpress.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/search-products

### Is there a cashexpress.fr API to search Cash Express products?

You do not need one. "Search Cash Express products" drives the real cashexpress.fr pages in a browser, so it works whether or not cashexpress.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to cashexpress.fr?

No. It only uses pages of cashexpress.fr that are reachable without signing in.

### Does it change anything on cashexpress.fr, or only read data?

It only reads. It looks things up on cashexpress.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashexpress.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashexpress.fr/search-products
