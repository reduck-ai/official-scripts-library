# Search GameSwap products

Automatically search GameSwap products on gameswap.ca. Searches the GameSwap (gameswap.ca, Canada) catalogue of video games, consoles, accessories, toys, books and trading cards, and returns one page of 8 products with their price in CAD ("from" price when conditions vary), picture, type and badge. Filters by stock and price range, sorts by relevance or price, and pages with `page`. A search with no match returns an empty list with the site's message.

- Site: gameswap.ca
- Address: `reduck/gameswap.ca/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gameswap.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): The site's sort. Default: relevance.
- `max_price` (number, optional)
- `min_price` (number, optional)
- `availability` (string, optional): The site's Availability filter: in stock, or out of stock. Omit for both.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `empty_reason` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search GameSwap products" do?

Searches the GameSwap (gameswap.ca, Canada) catalogue of video games, consoles, accessories, toys, books and trading cards, and returns one page of 8 products with their price in CAD ("from" price when conditions vary), picture, type and badge. Filters by stock and price range, sorts by relevance or price, and pages with `page`. A search with no match returns an empty list with the site's message.

### How do I automatically search GameSwap products on gameswap.ca?

Ask an AI agent connected to Reduck to run reduck/gameswap.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/search-products

### Is there a gameswap.ca API to search GameSwap products?

You do not need one. "Search GameSwap products" drives the real gameswap.ca pages in a browser, so it works whether or not gameswap.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, max_price, min_price, availability.

### What does it return?

It returns page, items, query, currency, empty_reason, has_next_page, total_results.

### Do I need to be logged in to gameswap.ca?

No. It only uses pages of gameswap.ca that are reachable without signing in.

### Does it change anything on gameswap.ca, or only read data?

It only reads. It looks things up on gameswap.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gameswap.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gameswap.ca/search-products
