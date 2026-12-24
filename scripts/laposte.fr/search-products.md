# Search La Poste shop products

Automatically search La Poste shop products on laposte.fr. Search the products of the laposte.fr shop (stamps, envelopes, letter boxes, and its marketplace) for a text, as the shop's search page shows them: name, URL and id, price and the price before a discount with the discount badge, brand, badges (for example "Livraison offerte"), and picture, in euros. Returns the total count the page states. An empty list when the shop finds nothing. When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: laposte.fr
- Address: `reduck/laposte.fr/search-products`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/laposte.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/laposte.fr/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the shop's search box.
- `limit` (integer, optional): The most products to return, from the first page of results (96 at most).

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search La Poste shop products" do?

Search the products of the laposte.fr shop (stamps, envelopes, letter boxes, and its marketplace) for a text, as the shop's search page shows them: name, URL and id, price and the price before a discount with the discount badge, brand, badges (for example "Livraison offerte"), and picture, in euros. Returns the total count the page states. An empty list when the shop finds nothing. When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search La Poste shop products on laposte.fr?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/search-products

### Is there a laposte.fr API to search La Poste shop products?

You do not need one. "Search La Poste shop products" drives the real laposte.fr pages in a browser, so it works whether or not laposte.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns url, items, currency, total_results.

### Do I need to be logged in to laposte.fr?

No. It only uses pages of laposte.fr that are reachable without signing in.

### Does it change anything on laposte.fr, or only read data?

It only reads. It looks things up on laposte.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/laposte.fr/search-products
