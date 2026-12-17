# Search PlayStation Store products

Automatically search PlayStation Store products on store.playstation.com. Search the PlayStation Store (store.playstation.com) of one country by free text, one page of 24 results at a time, as the store's own search page shows them: games, editions, bundles, add-ons, virtual currency and game pages (concepts). Returns the total number of results and has_next_page, and for each result its id, kind, name, link, platforms, price as a number and as the store writes it, the price before a discount and the discount, whether it is free, the subscription it comes with or is reduced for (PlayStation Plus, GTA+…), and its picture. A game page (concept) groups the products of one game and has no price. The store matches loosely: it returns results for words it does not know, and stops after a few pages (a page past its limit, or past the last one, gives an empty list). Prices are in the currency of the store's country, with tax.

- Site: store.playstation.com
- Address: `reduck/store.playstation.com/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.playstation.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.playstation.com/search-products
```

## Input

- `query` (string, required): Search words, for example "grand theft auto vi".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `locale` (string, optional): The store of one country, as its links write it: language-country, for example fr-fr (France), de-de (Germany), en-gb (United Kingdom), en-us (United States). It sets the catalogue, the language and the currency.

## Output

- `url` (string, required): The store's search page for this query and page.
- `page` (integer, required)
- `items` (array, required): The results in the store's order. Empty past the last page or past the store's paging limit.
- `query` (string, required)
- `locale` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of results the store states for the query.

## FAQ

### What does "Search PlayStation Store products" do?

Search the PlayStation Store (store.playstation.com) of one country by free text, one page of 24 results at a time, as the store's own search page shows them: games, editions, bundles, add-ons, virtual currency and game pages (concepts). Returns the total number of results and has_next_page, and for each result its id, kind, name, link, platforms, price as a number and as the store writes it, the price before a discount and the discount, whether it is free, the subscription it comes with or is reduced for (PlayStation Plus, GTA+…), and its picture. A game page (concept) groups the products of one game and has no price. The store matches loosely: it returns results for words it does not know, and stops after a few pages (a page past its limit, or past the last one, gives an empty list). Prices are in the currency of the store's country, with tax.

### How do I automatically search PlayStation Store products on store.playstation.com?

Ask an AI agent connected to Reduck to run reduck/store.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.playstation.com/search-products

### Is there a store.playstation.com API to search PlayStation Store products?

You do not need one. "Search PlayStation Store products" drives the real store.playstation.com pages in a browser, so it works whether or not store.playstation.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, locale.

### What does it return?

It returns url, page, items, query, locale, has_next_page, total_results.

### Do I need to be logged in to store.playstation.com?

No. It only uses pages of store.playstation.com that are reachable without signing in.

### Does it change anything on store.playstation.com, or only read data?

It only reads. It looks things up on store.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.playstation.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.playstation.com/search-products
