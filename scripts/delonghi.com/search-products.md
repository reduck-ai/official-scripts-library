# Search De'Longhi Germany products

Automatically search De'Longhi Germany products on delonghi.com. Search the products of De'Longhi's German store (delonghi.com/de-de), 9 a page: each product's name, link, model id, price in euros and the crossed-out price when reduced, the lowest price of the last 30 days, promotions, picture, Feefo rating and review count when Feefo answers, and EAN. Optional sort and filters (price range, discount, colour, series, category) by the ids each answer returns. A search with no match returns an empty list. The store delivers in Germany only and takes no postcode.

- Site: delonghi.com
- Address: `reduck/delonghi.com/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delonghi.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delonghi.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results, 9 products each; next_page of the previous answer.
- `sort` (string, optional): A sort by its id from sorting_options: price_ascending, price_descending, or the site's best-seller sort. Omit for the best matches.
- `refine` (array, optional): Filters as id=value, each taken from refinements[].options[].value of an earlier answer (price range, discount, colour, series, category).

## Output

- `url` (string, required)
- `items` (array, required)
- `total` (integer, required)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)
- `refinements` (array, optional)
- `sorting_options` (array, optional)

## FAQ

### What does "Search De'Longhi Germany products" do?

Search the products of De'Longhi's German store (delonghi.com/de-de), 9 a page: each product's name, link, model id, price in euros and the crossed-out price when reduced, the lowest price of the last 30 days, promotions, picture, Feefo rating and review count when Feefo answers, and EAN. Optional sort and filters (price range, discount, colour, series, category) by the ids each answer returns. A search with no match returns an empty list. The store delivers in Germany only and takes no postcode.

### How do I automatically search De'Longhi Germany products on delonghi.com?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/search-products

### Is there a delonghi.com API to search De'Longhi Germany products?

You do not need one. "Search De'Longhi Germany products" drives the real delonghi.com pages in a browser, so it works whether or not delonghi.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refine.

### What does it return?

It returns url, page, sort, items, query, total, currency, next_page, refinements, sorting_options.

### Do I need to be logged in to delonghi.com?

No. It only uses pages of delonghi.com that are reachable without signing in.

### Does it change anything on delonghi.com, or only read data?

It only reads. It looks things up on delonghi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delonghi.com/search-products
