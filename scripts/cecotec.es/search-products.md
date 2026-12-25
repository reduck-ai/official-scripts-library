# Search Cecotec products (cecotec.es)

Automatically search Cecotec products (cecotec.es) on cecotec.es. Searches Cecotec's official Spanish store by free text and returns the first results the search shows (about 20), in its order: id (for get-product), link, name, the kind of product written under it, price, the struck-through price when the product is on offer, and picture, with the count of results the page states. Cards show no stock, rating or delivery, so those fields are null: get-product has them. An empty list when the site says nothing matches. The site has no postcode or country picker: prices are for Spain.

- Site: cecotec.es
- Address: `reduck/cecotec.es/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cecotec.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cecotec.es/search-products
```

## Input

- `query` (string, required): Free-text search.

## Output

- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The count of results the page states.
- `currency` (string, required)

## FAQ

### What does "Search Cecotec products (cecotec.es)" do?

Searches Cecotec's official Spanish store by free text and returns the first results the search shows (about 20), in its order: id (for get-product), link, name, the kind of product written under it, price, the struck-through price when the product is on offer, and picture, with the count of results the page states. Cards show no stock, rating or delivery, so those fields are null: get-product has them. An empty list when the site says nothing matches. The site has no postcode or country picker: prices are for Spain.

### How do I automatically search Cecotec products (cecotec.es) on cecotec.es?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/search-products

### Is there a cecotec.es API to search Cecotec products (cecotec.es)?

You do not need one. "Search Cecotec products (cecotec.es)" drives the real cecotec.es pages in a browser, so it works whether or not cecotec.es offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns items, query, total, currency.

### Do I need to be logged in to cecotec.es?

No. It only uses pages of cecotec.es that are reachable without signing in.

### Does it change anything on cecotec.es, or only read data?

It only reads. It looks things up on cecotec.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cecotec.es/search-products
