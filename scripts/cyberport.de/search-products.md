# Search cyberport.de products

Automatically search cyberport.de products on cyberport.de. Search the cyberport.de shop (Germany) by free text, optionally only the products on sale. Returns the first page of results (20 products) in the shop's order: article number, name, brand, link, price in euros with the struck-through UVP and any tick-box discount the price box offers, picture, rating and review count, sale flag and bullet points, and the total count of matches. Availability and the shipping line are left null here: get-product gives them. The shop names no delivery place: prices are for delivery in Germany. An empty list means the shop found nothing.

- Site: cyberport.de
- Address: `reduck/cyberport.de/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyberport.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyberport.de/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "iphone 17".
- `sale` (boolean, optional): Only the products the shop marks as Sale (its "Sale" filter).

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `total_results` (integer, required)

## FAQ

### What does "Search cyberport.de products" do?

Search the cyberport.de shop (Germany) by free text, optionally only the products on sale. Returns the first page of results (20 products) in the shop's order: article number, name, brand, link, price in euros with the struck-through UVP and any tick-box discount the price box offers, picture, rating and review count, sale flag and bullet points, and the total count of matches. Availability and the shipping line are left null here: get-product gives them. The shop names no delivery place: prices are for delivery in Germany. An empty list means the shop found nothing.

### How do I automatically search cyberport.de products on cyberport.de?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/search-products

### Is there a cyberport.de API to search cyberport.de products?

You do not need one. "Search cyberport.de products" drives the real cyberport.de pages in a browser, so it works whether or not cyberport.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: sale.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to cyberport.de?

No. It only uses pages of cyberport.de that are reachable without signing in.

### Does it change anything on cyberport.de, or only read data?

It only reads. It looks things up on cyberport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyberport.de/search-products
