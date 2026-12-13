# Search Polk Audio products

Automatically search Polk Audio products on polkaudio.com. Search the products of the Polk Audio US store (polkaudio.com/en-us) by free-text query, with the site's sorts and the filters of its left column (product type, series, finish, streaming, inputs and others), whose ids the answer gives in filters. Returns one page of results (about 18 a page): each item's product id, variant id, name, tagline, URL, image, price and MSRP before a discount in USD with the labels the page shows, and its badge (for example "Sale" or "Refurbished"). total is the result count the page states; has_next_page says when to stop. A query that matches a category opens that category's page, as on the site. A query with no match returns items empty. A sort or a filter the page does not offer is refused.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example soundbar or bluetooth.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): A sort by its id from sorts: Featured, top-sellers, price-low-to-high, price-high-to-low, product-name-ascending, product-name-descending. Omit for the site's default order.
- `refinements` (array, optional): Filters as group:value, with the ids from filters of an earlier call, for example finish:Black or audioStreaming:bluetooth. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches.
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required): The filters the page offers for this search, each with its values; pass group:value in refinements.
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): The number of products the page states, across all pages. Null when the page states none.

## FAQ

### What does "Search Polk Audio products" do?

Search the products of the Polk Audio US store (polkaudio.com/en-us) by free-text query, with the site's sorts and the filters of its left column (product type, series, finish, streaming, inputs and others), whose ids the answer gives in filters. Returns one page of results (about 18 a page): each item's product id, variant id, name, tagline, URL, image, price and MSRP before a discount in USD with the labels the page shows, and its badge (for example "Sale" or "Refurbished"). total is the result count the page states; has_next_page says when to stop. A query that matches a category opens that category's page, as on the site. A query with no match returns items empty. A sort or a filter the page does not offer is refused.

### How do I automatically search Polk Audio products on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/search-products

### Is there a polkaudio.com API to search Polk Audio products?

You do not need one. "Search Polk Audio products" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refinements.

### What does it return?

It returns url, page, items, query, sorts, total, filters, currency, has_next_page.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It only reads. It looks things up on polkaudio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/search-products
