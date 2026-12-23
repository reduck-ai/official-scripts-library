# Search FullH4rd products

Automatically search FullH4rd products on fullh4rd.com.ar. Search the FullH4rd (Argentina) computer store by free text, with its sort order, one filter from the Marca chips of the page and paging (12 results a page). Returns the items of one page: id, URL, name, category line, price (the special price for debit, transfer or cash, in Argentine pesos), the struck-through price the card shows, and picture; plus has_next_page and the Marca filters the page offers (brands and other tags, to pass back as brand). Cards show no stock, rating or delivery, so those fields are null: Get FullH4rd product gives them. A search with no match returns an empty list.

- Site: fullh4rd.com.ar
- Address: `reduck/fullh4rd.com.ar/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fullh4rd.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 12 results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: price_asc (lowest price, the site's default), price_desc (highest price), name_asc (name).
- `brand` (string, optional): A brand filter, by its id from brands of an earlier search with the same query (for example logitech).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `brands` (array, required): The brand filters the page offers, to pass back as brand.
- `currency` (string, required): ARS: every price of the store is in Argentine pesos.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search FullH4rd products" do?

Search the FullH4rd (Argentina) computer store by free text, with its sort order, one filter from the Marca chips of the page and paging (12 results a page). Returns the items of one page: id, URL, name, category line, price (the special price for debit, transfer or cash, in Argentine pesos), the struck-through price the card shows, and picture; plus has_next_page and the Marca filters the page offers (brands and other tags, to pass back as brand). Cards show no stock, rating or delivery, so those fields are null: Get FullH4rd product gives them. A search with no match returns an empty list.

### How do I automatically search FullH4rd products on fullh4rd.com.ar?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/search-products

### Is there a fullh4rd.com.ar API to search FullH4rd products?

You do not need one. "Search FullH4rd products" drives the real fullh4rd.com.ar pages in a browser, so it works whether or not fullh4rd.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand.

### What does it return?

It returns url, page, items, query, brands, currency, has_next_page.

### Do I need to be logged in to fullh4rd.com.ar?

No. It only uses pages of fullh4rd.com.ar that are reachable without signing in.

### Does it change anything on fullh4rd.com.ar, or only read data?

It only reads. It looks things up on fullh4rd.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fullh4rd.com.ar/search-products
