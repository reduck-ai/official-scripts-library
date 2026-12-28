# Search Bertrand books

Automatically search Bertrand books on bertrand.pt. Search the books of Bertrand (bertrand.pt), Portugal's bookshop, 20 results a page: each book's id, URL, title, author, price in euros, price before a discount, card badge (for example "10% cartão"), labels such as "portes grátis", picture, rating and review count. Optional: a sort the site offers (ranking, newest, price, title), a filter taken from filters (author, collection, publisher) and a page number. Returns the total count the site states and the filters it offers for this search. An empty list when the site finds nothing. Prices and delivery are those of Portugal: the site has no place picker.

- Site: bertrand.pt
- Address: `reduck/bertrand.pt/search-products`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bertrand.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/search-products
```

## Input

- `query` (string, required): Words to search for: a title, an author, an ISBN.
- `page` (integer, optional): Page of 20 results, from 1.
- `sort` (string, optional): Order of the results. Omit for the site's default (relevance).
- `filter` (string, optional): The id of one filter from filters of an earlier call with the same query (an author, a collection, a publisher). Only with page 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `filters` (array | null, required): Null when the site refused its filter panel to this browser: the results are still those of the search.
- `total_results` (integer | null, required)
- `currency` (string | null, optional)
- `has_more` (boolean, optional)

## FAQ

### What does "Search Bertrand books" do?

Search the books of Bertrand (bertrand.pt), Portugal's bookshop, 20 results a page: each book's id, URL, title, author, price in euros, price before a discount, card badge (for example "10% cartão"), labels such as "portes grátis", picture, rating and review count. Optional: a sort the site offers (ranking, newest, price, title), a filter taken from filters (author, collection, publisher) and a page number. Returns the total count the site states and the filters it offers for this search. An empty list when the site finds nothing. Prices and delivery are those of Portugal: the site has no place picker.

### How do I automatically search Bertrand books on bertrand.pt?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/search-products

### Is there a bertrand.pt API to search Bertrand books?

You do not need one. "Search Bertrand books" drives the real bertrand.pt pages in a browser, so it works whether or not bertrand.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filter.

### What does it return?

It returns page, items, filters, currency, has_more, total_results.

### Do I need to be logged in to bertrand.pt?

No. It only uses pages of bertrand.pt that are reachable without signing in.

### Does it change anything on bertrand.pt, or only read data?

It only reads. It looks things up on bertrand.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bertrand.pt/search-products
