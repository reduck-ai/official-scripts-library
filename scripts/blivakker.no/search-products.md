# Search Blivakker products

Automatically search Blivakker products on blivakker.no. Search blivakker.no, Norway's beauty shop, and get one page of up to 42 products: id, link, brand, name, price in NOK as shown first (a member price keeps its label and condition, such as "Medlemspris:" and "Gjelder ved kjøp av 2"), price before the discount, savings, picture, stars and review count, badges (such as "Utsolgt", "Prisfavoritt") and stock. Sort by best sellers, A to Z, lowest or highest price, newest, highest discount, best rated or relevance. Pass skip (a multiple of 42) for the next page. A search that names a brand or a category opens that page, and its products are returned. A search with no match returns an empty list.

- Site: blivakker.no
- Address: `reduck/blivakker.no/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blivakker.no/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blivakker.no/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the site's search box.
- `skip` (integer, optional): How many results to skip: 0, 42, 84… next_skip of the previous page.
- `sort` (string, optional): Order of the results. Omit for the site's default.

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string, required)
- `total` (integer | null, optional)
- `heading` (string | null, optional)
- `next_skip` (integer | null, optional)

## FAQ

### What does "Search Blivakker products" do?

Search blivakker.no, Norway's beauty shop, and get one page of up to 42 products: id, link, brand, name, price in NOK as shown first (a member price keeps its label and condition, such as "Medlemspris:" and "Gjelder ved kjøp av 2"), price before the discount, savings, picture, stars and review count, badges (such as "Utsolgt", "Prisfavoritt") and stock. Sort by best sellers, A to Z, lowest or highest price, newest, highest discount, best rated or relevance. Pass skip (a multiple of 42) for the next page. A search that names a brand or a category opens that page, and its products are returned. A search with no match returns an empty list.

### How do I automatically search Blivakker products on blivakker.no?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/search-products

### Is there a blivakker.no API to search Blivakker products?

You do not need one. "Search Blivakker products" drives the real blivakker.no pages in a browser, so it works whether or not blivakker.no offers an API for this.

### What information do I need to provide?

Required: query. Optional: skip, sort.

### What does it return?

It returns url, items, total, heading, currency, next_skip.

### Do I need to be logged in to blivakker.no?

No. It only uses pages of blivakker.no that are reachable without signing in.

### Does it change anything on blivakker.no, or only read data?

It only reads. It looks things up on blivakker.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blivakker.no/search-products
