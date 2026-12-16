# Search Meta Store products

Automatically search Meta Store products on meta.com. Search the Meta Store (meta.com, US) by free text, as its Store results tab does: the products found (Quest headsets, AI glasses, accessories, refurbished units), each with its name, URL, picture and result id, in the store's order, plus the store's marketing pages it lists beside them. The search page shows no price, rating or stock for a result: those fields are null here, and Get Meta Store product gives them from the product's URL. The store lists at most about 15 results and has no paging, sort or filter. A query that matches nothing returns empty lists. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: meta.com
- Address: `reduck/meta.com/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/meta.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/meta.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "quest 3" or "ray-ban".

## Output

- `url` (string, required)
- `items` (array, required): The products of the Store tab, in page order. Empty when nothing matches.
- `pages` (array, required): The marketing pages ("Explore") the Store tab lists beside the products.
- `query` (string, required)
- `currency` (string | null, required): Null: the search page shows no price.

## FAQ

### What does "Search Meta Store products" do?

Search the Meta Store (meta.com, US) by free text, as its Store results tab does: the products found (Quest headsets, AI glasses, accessories, refurbished units), each with its name, URL, picture and result id, in the store's order, plus the store's marketing pages it lists beside them. The search page shows no price, rating or stock for a result: those fields are null here, and Get Meta Store product gives them from the product's URL. The store lists at most about 15 results and has no paging, sort or filter. A query that matches nothing returns empty lists. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Meta Store products on meta.com?

Ask an AI agent connected to Reduck to run reduck/meta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/search-products

### Is there a meta.com API to search Meta Store products?

You do not need one. "Search Meta Store products" drives the real meta.com pages in a browser, so it works whether or not meta.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, pages, query, currency.

### Do I need to be logged in to meta.com?

No. It only uses pages of meta.com that are reachable without signing in.

### Does it change anything on meta.com, or only read data?

It only reads. It looks things up on meta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/meta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/meta.com/search-products
