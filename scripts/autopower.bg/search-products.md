# Search AutoPower.bg car parts

Automatically search AutoPower.bg car parts on autopower.bg. Search the AutoPower.bg car parts store by part number, OEM number, brand, model or name, as its search box does. Returns the products the search lists, in the store's order, each with its name, link, id, brand, price in euros with VAT, the price before a discount and the discount label when the part is reduced, its picture, the axle or side it fits when shown, and its technical details. Returns the total the store counts, and limit cuts the list. A search that matches only categories (for example "накладки") returns no product and lists those categories; a search with no match returns an empty list. The store shows no stock, delivery or rating on its search results: those fields are null.

- Site: autopower.bg
- Address: `reduck/autopower.bg/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autopower.bg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autopower.bg/search-products
```

## Input

- `query` (string, required): What to search: a part number or OEM number (GDB1330), a car brand and model (BMW E46), an engine code, or a part name.
- `limit` (integer, optional): The most products to return.

## Output

- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `complete` (boolean, optional)
- `categories` (array, optional)
- `result_label` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search AutoPower.bg car parts" do?

Search the AutoPower.bg car parts store by part number, OEM number, brand, model or name, as its search box does. Returns the products the search lists, in the store's order, each with its name, link, id, brand, price in euros with VAT, the price before a discount and the discount label when the part is reduced, its picture, the axle or side it fits when shown, and its technical details. Returns the total the store counts, and limit cuts the list. A search that matches only categories (for example "накладки") returns no product and lists those categories; a search with no match returns an empty list. The store shows no stock, delivery or rating on its search results: those fields are null.

### How do I automatically search AutoPower.bg car parts on autopower.bg?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/search-products

### Is there a autopower.bg API to search AutoPower.bg car parts?

You do not need one. "Search AutoPower.bg car parts" drives the real autopower.bg pages in a browser, so it works whether or not autopower.bg offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns items, query, complete, currency, categories, result_label, total_results.

### Do I need to be logged in to autopower.bg?

No. It only uses pages of autopower.bg that are reachable without signing in.

### Does it change anything on autopower.bg, or only read data?

It only reads. It looks things up on autopower.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autopower.bg/search-products
