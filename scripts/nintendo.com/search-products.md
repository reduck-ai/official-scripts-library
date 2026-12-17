# Search Nintendo store products

Automatically search Nintendo store products on nintendo.com. Search the US Nintendo store (nintendo.com/us) by free text, as its search page does in its Shop tab: games, DLC, hardware and merchandise. Returns one page of 40 results in the store's order, with each product's name, URL, price in US dollars (0 for a free download), regular price and percent off while it is on sale, the end of the sale, picture, availability label, category, platform, release date and publisher, plus the total count and has_next_page. A search with no match returns an empty list. Nintendo shows no ratings, reviews or delivery prices on its results: those fields are null. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: nintendo.com
- Address: `reduck/nintendo.com/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nintendo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nintendo.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 40 results a page. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): The count of products that match the search.

## FAQ

### What does "Search Nintendo store products" do?

Search the US Nintendo store (nintendo.com/us) by free text, as its search page does in its Shop tab: games, DLC, hardware and merchandise. Returns one page of 40 results in the store's order, with each product's name, URL, price in US dollars (0 for a free download), regular price and percent off while it is on sale, the end of the sale, picture, availability label, category, platform, release date and publisher, plus the total count and has_next_page. A search with no match returns an empty list. Nintendo shows no ratings, reviews or delivery prices on its results: those fields are null. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Nintendo store products on nintendo.com?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/search-products

### Is there a nintendo.com API to search Nintendo store products?

You do not need one. "Search Nintendo store products" drives the real nintendo.com pages in a browser, so it works whether or not nintendo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to nintendo.com?

No. It only uses pages of nintendo.com that are reachable without signing in.

### Does it change anything on nintendo.com, or only read data?

It only reads. It looks things up on nintendo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nintendo.com/search-products
