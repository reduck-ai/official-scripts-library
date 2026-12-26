# Search GameLoot products

Automatically search GameLoot products on gameloot.in. Search GameLoot (gameloot.in), the Indian store of new and pre-owned consoles, games, PC parts and electronics. Returns one page of 12 results as the site lists them: each product's URL, id, name, price in INR, price before a discount when shown, sale flag, picture, stock line, condition (New, Pre-owned) and card labels. Optional: the site's sort and its On sale filter, and the page number. An empty list means the site found no match. Rating and delivery are not on the result cards: GameLoot product gives them.

- Site: gameloot.in
- Address: `reduck/gameloot.in/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gameloot.in/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gameloot.in/search-products
```

## Input

- `query` (string, required): The search terms, as typed in the site's search box.
- `page` (integer, optional): The page of results, 12 per page.
- `sort` (string, optional): The site's sort: default, popularity, rating (average rating), date (latest), price (low to high), price-desc (high to low).
- `onSale` (boolean, optional): Keep only the products on sale (the site's On sale filter).

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search GameLoot products" do?

Search GameLoot (gameloot.in), the Indian store of new and pre-owned consoles, games, PC parts and electronics. Returns one page of 12 results as the site lists them: each product's URL, id, name, price in INR, price before a discount when shown, sale flag, picture, stock line, condition (New, Pre-owned) and card labels. Optional: the site's sort and its On sale filter, and the page number. An empty list means the site found no match. Rating and delivery are not on the result cards: GameLoot product gives them.

### How do I automatically search GameLoot products on gameloot.in?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/search-products

### Is there a gameloot.in API to search GameLoot products?

You do not need one. "Search GameLoot products" drives the real gameloot.in pages in a browser, so it works whether or not gameloot.in offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, onSale.

### What does it return?

It returns url, items, currency, has_next_page, total_results.

### Do I need to be logged in to gameloot.in?

No. It only uses pages of gameloot.in that are reachable without signing in.

### Does it change anything on gameloot.in, or only read data?

It only reads. It looks things up on gameloot.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gameloot.in/search-products
