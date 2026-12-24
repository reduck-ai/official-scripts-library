# Search G2A products

Automatically search G2A products on g2a.com. Search the G2A.COM marketplace (game keys, accounts, gift cards, software) in its Polish store, in PLN, with G2A's own filters: sort order, price range, and the facets of its left column (platform, type, region, device, genre…), whose values the result lists in filters. Returns one page of results (about 18): each product's id, URL, name, price, price before the discount and the discount label, picture, its platform, type and region as the card lists them, the activation line for the visitor's country, and the card's label (a seller count, or sponsored). Returns the result count, the page, the last page number and the filters with their values. A search with no match returns an empty list.

- Site: g2a.com
- Address: `reduck/g2a.com/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/g2a.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/g2a.com/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. "minecraft".
- `page` (integer, optional)
- `sort` (string, optional): G2A's sort order. Omit for best match.
- `filters` (array, optional): Facet values as facet:value, taken from the filters of an earlier result, e.g. "platform:1" for Steam, "type:10".
- `price_max` (number, optional)
- `price_min` (number, optional)

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `last_page` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search G2A products" do?

Search the G2A.COM marketplace (game keys, accounts, gift cards, software) in its Polish store, in PLN, with G2A's own filters: sort order, price range, and the facets of its left column (platform, type, region, device, genre…), whose values the result lists in filters. Returns one page of results (about 18): each product's id, URL, name, price, price before the discount and the discount label, picture, its platform, type and region as the card lists them, the activation line for the visitor's country, and the card's label (a seller count, or sponsored). Returns the result count, the page, the last page number and the filters with their values. A search with no match returns an empty list.

### How do I automatically search G2A products on g2a.com?

Ask an AI agent connected to Reduck to run reduck/g2a.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/search-products

### Is there a g2a.com API to search G2A products?

You do not need one. "Search G2A products" drives the real g2a.com pages in a browser, so it works whether or not g2a.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, last_page, total_results.

### Do I need to be logged in to g2a.com?

No. It only uses pages of g2a.com that are reachable without signing in.

### Does it change anything on g2a.com, or only read data?

It only reads. It looks things up on g2a.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/g2a.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/g2a.com/search-products
