# Search bonprix.cz products

Automatically search bonprix.cz products on bonprix.cz. Search the Czech bonprix shop (bonprix.cz) by free text. Returns one page of up to 65 results as the search page lists them: each product's URL (the form Get bonprix.cz product takes), name, price in Czech crowns, the struck-through price and discount percent when it is reduced, the earlier price, its colour and the other colours with their prices, the sale, premium and new flags, its pictures, and as coupon the discount code the shop's top bar offers, with its condition (for example 10% off a first order above a minimum value), or null. Also the total count and whether a next page exists. For some words (for example "šaty") the shop opens a category page instead of results: the script then returns that page's first 65 products and its URL in redirected_to; a page past the first of such a category is refused. An empty list means the shop found nothing. The shop delivers only within Czechia and shows no delivery place, so the result takes no postcode or country.

- Site: bonprix.cz
- Address: `reduck/bonprix.cz/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/search-products
```

## Input

- `query` (string, required): Free-text search, in Czech (for example "pruhovaný svetr").
- `page` (integer, optional): Result page, 65 results a page. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `redirected_to` (string | null, optional): The category page the shop opened instead of search results, or null.

## FAQ

### What does "Search bonprix.cz products" do?

Search the Czech bonprix shop (bonprix.cz) by free text. Returns one page of up to 65 results as the search page lists them: each product's URL (the form Get bonprix.cz product takes), name, price in Czech crowns, the struck-through price and discount percent when it is reduced, the earlier price, its colour and the other colours with their prices, the sale, premium and new flags, its pictures, and as coupon the discount code the shop's top bar offers, with its condition (for example 10% off a first order above a minimum value), or null. Also the total count and whether a next page exists. For some words (for example "šaty") the shop opens a category page instead of results: the script then returns that page's first 65 products and its URL in redirected_to; a page past the first of such a category is refused. An empty list means the shop found nothing. The shop delivers only within Czechia and shows no delivery place, so the result takes no postcode or country.

### How do I automatically search bonprix.cz products on bonprix.cz?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/search-products

### Is there a bonprix.cz API to search bonprix.cz products?

You do not need one. "Search bonprix.cz products" drives the real bonprix.cz pages in a browser, so it works whether or not bonprix.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, redirected_to, total_results.

### Do I need to be logged in to bonprix.cz?

No. It only uses pages of bonprix.cz that are reachable without signing in.

### Does it change anything on bonprix.cz, or only read data?

It only reads. It looks things up on bonprix.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.cz/search-products
