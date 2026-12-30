# Search Buscalibre Chile products

Automatically search Buscalibre Chile products on buscalibre.cl. Search Buscalibre Chile (buscalibre.cl), a bookshop, by title, author or ISBN, one page of up to 50 results at a time, with the site's sort orders, its physical or digital filter and the refinements of its left column (category, language, author, publisher, year, binding). Each result has its id, ISBN, name, URL, author, edition details, price and price before the discount in Chilean pesos, the discount label, picture, rating, review count, condition (Nuevo or Usado) and badges (for example Rápido). Returns the result count and every refinement the page offers with the value to pass back. When the search leads straight to a product, as an ISBN does, that one product is returned. A search with no match, or a page past the last one, returns an empty list with the message the page shows. The result cards show no stock or delivery line: Get Buscalibre Chile product gives them.

- Site: buscalibre.cl
- Address: `reduck/buscalibre.cl/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.cl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/search-products
```

## Input

- `query` (string, required): A title, an author or an ISBN.
- `page` (integer, optional): Result page, 50 results each. has_next_page says when to stop.
- `sort` (string, optional): relevance (Relevancia), price-asc (Menor precio) or best-sellers (Más Vendidos).
- `limit` (integer, optional): The most results to return from the page. Default: all of them.
- `format` (string, optional): all (Todos los libros), physical (Libros Físicos) or digital (Libros Digitales).
- `refinements` (array, optional): Filters of the left column, each as group:value, taken from refinements of an earlier call: fc:Y (a category, one at most), fl:ingles (language), fa:j k rowling (author), fe:salamandra (publisher), fy:2020 (year), ff:tapa dura (binding; the site can list it as applied without narrowing the results). Values of one group are alternatives.

## Output

- `url` (string, required): The page the search ended on: a product page when the search leads straight to one.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The count the page states. Null when it states none.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `message` (string | null, optional): What the page says when it lists nothing, for example that the matches are out of stock.
- `refinements` (array, optional)

## FAQ

### What does "Search Buscalibre Chile products" do?

Search Buscalibre Chile (buscalibre.cl), a bookshop, by title, author or ISBN, one page of up to 50 results at a time, with the site's sort orders, its physical or digital filter and the refinements of its left column (category, language, author, publisher, year, binding). Each result has its id, ISBN, name, URL, author, edition details, price and price before the discount in Chilean pesos, the discount label, picture, rating, review count, condition (Nuevo or Usado) and badges (for example Rápido). Returns the result count and every refinement the page offers with the value to pass back. When the search leads straight to a product, as an ISBN does, that one product is returned. A search with no match, or a page past the last one, returns an empty list with the message the page shows. The result cards show no stock or delivery line: Get Buscalibre Chile product gives them.

### How do I automatically search Buscalibre Chile products on buscalibre.cl?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/search-products

### Is there a buscalibre.cl API to search Buscalibre Chile products?

You do not need one. "Search Buscalibre Chile products" drives the real buscalibre.cl pages in a browser, so it works whether or not buscalibre.cl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, format, refinements.

### What does it return?

It returns url, page, items, query, total, message, currency, refinements, has_next_page.

### Do I need to be logged in to buscalibre.cl?

No. It only uses pages of buscalibre.cl that are reachable without signing in.

### Does it change anything on buscalibre.cl, or only read data?

It only reads. It looks things up on buscalibre.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.cl/search-products
