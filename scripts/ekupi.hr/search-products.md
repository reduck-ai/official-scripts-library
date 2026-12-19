# Search eKupi.hr products

Automatically search eKupi.hr products on ekupi.hr. Search eKupi.hr, the Croatian online shop, by free text, with its sort and paging. Returns one page of 25 results: each product's id, name, URL, price and the struck-through price before a discount, in euros, its picture, its rating, the delivery line of its card, its badges (for example "Isporuka odmah") and its card-payment offer. eKupi can answer a search with a category page filtered on the query (an "iphone" search opens the Apple phones); the products of that page are returned and url gives where the browser ended. A search with no match returns an empty list. When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ekupi.hr
- Address: `reduck/ekupi.hr/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ekupi.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/search-products
```

## Input

- `query` (string, required): Free-text search query, in any language (the site is in Croatian).
- `page` (integer, optional): Result page, 25 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order as eKupi offers it: relevance (default), topRated (highest rating), name-asc, name-desc, price-asc (lowest price first), price-desc.

## Output

- `url` (string, required): The page the browser ended on: a search page, or a category page eKupi opened for the query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: eKupi.hr prices in euros.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page states ("536 pronađenih proizvoda"). Null when it states none.

## FAQ

### What does "Search eKupi.hr products" do?

Search eKupi.hr, the Croatian online shop, by free text, with its sort and paging. Returns one page of 25 results: each product's id, name, URL, price and the struck-through price before a discount, in euros, its picture, its rating, the delivery line of its card, its badges (for example "Isporuka odmah") and its card-payment offer. eKupi can answer a search with a category page filtered on the query (an "iphone" search opens the Apple phones); the products of that page are returned and url gives where the browser ended. A search with no match returns an empty list. When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search eKupi.hr products on ekupi.hr?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/search-products

### Is there a ekupi.hr API to search eKupi.hr products?

You do not need one. "Search eKupi.hr products" drives the real ekupi.hr pages in a browser, so it works whether or not ekupi.hr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to ekupi.hr?

No. It only uses pages of ekupi.hr that are reachable without signing in.

### Does it change anything on ekupi.hr, or only read data?

It only reads. It looks things up on ekupi.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ekupi.hr/search-products
