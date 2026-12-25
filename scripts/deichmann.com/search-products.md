# Search Deichmann products

Automatically search Deichmann products on deichmann.com. Search the German Deichmann shop (deichmann.com/de-de) by free text, with its sort orders and paging (24 results a page). Each result gives its id, URL, name (brand and model), brand, price and the struck-through price before a sale with the discount badge and the 30-day lowest price the card shows, currency, badges (for example "-50%" or "Online Exklusiv"), colour and the other colours of the model, pictures and whether it is sold out. Cards show no rating, stock or delivery line: those fields are null; Get Deichmann product gives them. Returns total_results and has_next_page. An empty list means the shop found nothing.

- Site: deichmann.com
- Address: `reduck/deichmann.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deichmann.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deichmann.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "sneaker" or "adidas".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: default (most relevant), new-desc (newest), price-asc, price-desc, reduction-desc (highest discount).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Deichmann products" do?

Search the German Deichmann shop (deichmann.com/de-de) by free text, with its sort orders and paging (24 results a page). Each result gives its id, URL, name (brand and model), brand, price and the struck-through price before a sale with the discount badge and the 30-day lowest price the card shows, currency, badges (for example "-50%" or "Online Exklusiv"), colour and the other colours of the model, pictures and whether it is sold out. Cards show no rating, stock or delivery line: those fields are null; Get Deichmann product gives them. Returns total_results and has_next_page. An empty list means the shop found nothing.

### How do I automatically search Deichmann products on deichmann.com?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/search-products

### Is there a deichmann.com API to search Deichmann products?

You do not need one. "Search Deichmann products" drives the real deichmann.com pages in a browser, so it works whether or not deichmann.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to deichmann.com?

No. It only uses pages of deichmann.com that are reachable without signing in.

### Does it change anything on deichmann.com, or only read data?

It only reads. It looks things up on deichmann.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deichmann.com/search-products
