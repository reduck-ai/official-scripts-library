# Search Bocage products

Automatically search Bocage products on bocage.fr. Search bocage.fr (Bocage shoes, bags and accessories, France) by free text, with the site's sort and its pages of 24 results. Returns query, page, url, currency, has_next_page and items: each with its id, url, name, price, list_price (the struck-through price during a sale) and the discount the card shows, its picture, its colours with their links, its sizes with their stock, and the "Made in" badge. Prices are in euros. When nothing matches, items is empty and message gives the site's words. The site shows no rating, coupon or delivery line on its cards: those fields are null.

- Site: bocage.fr
- Address: `reduck/bocage.fr/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bocage.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bocage.fr/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "bottines" or "mocassin".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (Pertinence, the default), position_asc (Position), price_asc (Prix croissant), price_desc (Prix décroissant).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `message` (string | null, required): The site's words when nothing matches. Null otherwise.
- `currency` (string, required): EUR: the currency of every price.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Bocage products" do?

Search bocage.fr (Bocage shoes, bags and accessories, France) by free text, with the site's sort and its pages of 24 results. Returns query, page, url, currency, has_next_page and items: each with its id, url, name, price, list_price (the struck-through price during a sale) and the discount the card shows, its picture, its colours with their links, its sizes with their stock, and the "Made in" badge. Prices are in euros. When nothing matches, items is empty and message gives the site's words. The site shows no rating, coupon or delivery line on its cards: those fields are null.

### How do I automatically search Bocage products on bocage.fr?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/search-products

### Is there a bocage.fr API to search Bocage products?

You do not need one. "Search Bocage products" drives the real bocage.fr pages in a browser, so it works whether or not bocage.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, message, currency, has_next_page.

### Do I need to be logged in to bocage.fr?

No. It only uses pages of bocage.fr that are reachable without signing in.

### Does it change anything on bocage.fr, or only read data?

It only reads. It looks things up on bocage.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bocage.fr/search-products
