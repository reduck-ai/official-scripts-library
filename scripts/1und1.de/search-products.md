# Search 1&1 products

Automatically search 1&1 products on 1und1.de. Search 1&1 (1und1.de) with its own search box, for its devices and contracts. Returns the results of one tab of the results page, in its order: by default "Handy & Tarife" (devices, phone contracts and their guide pages on mobile.1und1.de), or "DSL", "sonstige" or all of them. Each result has its link, its title and description as the page writes them, its picture and its path, which 1und1.de/get-product takes for a device. The results page shows no price, rating or delivery: those fields are null, and get-product gives the monthly price of a device. total gives the count the tab shows. An empty list means 1&1 found nothing for the query in that tab.

- Site: 1und1.de
- Address: `reduck/1und1.de/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1und1.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1und1.de/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the search box (iPhone 17, Galaxy, Glasfaser).
- `tab` (string, optional): The tab of the results page: mobile (Handy & Tarife, the default), dsl (DSL), other (sonstige) or all (alle, help pages included).
- `limit` (integer, optional): The most results to return, from the first.

## Output

- `tab` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): Null: the results page shows no price.
- `total` (integer, optional)
- `complete` (boolean, optional): False when limit cut the list.

## FAQ

### What does "Search 1&1 products" do?

Search 1&1 (1und1.de) with its own search box, for its devices and contracts. Returns the results of one tab of the results page, in its order: by default "Handy & Tarife" (devices, phone contracts and their guide pages on mobile.1und1.de), or "DSL", "sonstige" or all of them. Each result has its link, its title and description as the page writes them, its picture and its path, which 1und1.de/get-product takes for a device. The results page shows no price, rating or delivery: those fields are null, and get-product gives the monthly price of a device. total gives the count the tab shows. An empty list means 1&1 found nothing for the query in that tab.

### How do I automatically search 1&1 products on 1und1.de?

Ask an AI agent connected to Reduck to run reduck/1und1.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/search-products

### Is there a 1und1.de API to search 1&1 products?

You do not need one. "Search 1&1 products" drives the real 1und1.de pages in a browser, so it works whether or not 1und1.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: tab, limit.

### What does it return?

It returns tab, items, query, total, complete, currency.

### Do I need to be logged in to 1und1.de?

No. It only uses pages of 1und1.de that are reachable without signing in.

### Does it change anything on 1und1.de, or only read data?

It only reads. It looks things up on 1und1.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1und1.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1und1.de/search-products
