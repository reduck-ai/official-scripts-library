# Search Blue Nile jewelry

Automatically search Blue Nile jewelry on bluenile.com. Search Blue Nile's jewelry by free text, as its site search does. Returns the total number of matches Blue Nile states and the first results it shows (up to 32): each item's id, name, URL, price paid now, price before the discount and the discount label when the item is reduced, picture, rating and review count. Prices are in US dollars. When Blue Nile finds nothing for the query it shows its whole jewelry gallery instead; the run then returns that gallery as Blue Nile does. When Blue Nile refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: bluenile.com
- Address: `reduck/bluenile.com/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bluenile.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bluenile.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example "sapphire earrings".

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `title` (string | null, optional)

## FAQ

### What does "Search Blue Nile jewelry" do?

Search Blue Nile's jewelry by free text, as its site search does. Returns the total number of matches Blue Nile states and the first results it shows (up to 32): each item's id, name, URL, price paid now, price before the discount and the discount label when the item is reduced, picture, rating and review count. Prices are in US dollars. When Blue Nile finds nothing for the query it shows its whole jewelry gallery instead; the run then returns that gallery as Blue Nile does. When Blue Nile refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Blue Nile jewelry on bluenile.com?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/search-products

### Is there a bluenile.com API to search Blue Nile jewelry?

You do not need one. "Search Blue Nile jewelry" drives the real bluenile.com pages in a browser, so it works whether or not bluenile.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, title, total, currency.

### Do I need to be logged in to bluenile.com?

No. It only uses pages of bluenile.com that are reachable without signing in.

### Does it change anything on bluenile.com, or only read data?

It only reads. It looks things up on bluenile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bluenile.com/search-products
