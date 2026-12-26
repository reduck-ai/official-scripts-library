# Search Casa del Libro products

Automatically search Casa del Libro products on casadellibro.com. Search casadellibro.com (Spain) by free text: books, ebooks, audiobooks, comics and stationery. Returns one page of results as the site lists them (19 a page), with the site's sort orders: relevance, newest, price ascending or descending, title A-Z or Z-A, and rating. Each item gives its id, URL, name, authors, format, product type, price and the price before the discount in euros, picture, availability as the site writes it ("Con stock", "Preventa", "Agotado", "Descatalogado"), rating out of 5 and review count. An item that Casa del Libro no longer sells itself (out of print or sold out) shows no price: its price is null and its page lists other sellers. has_next_page is false on the last page; a search with no match returns an empty list. The site has no delivery place picker: prices and availability are those of Spain.

- Site: casadellibro.com
- Address: `reduck/casadellibro.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casadellibro.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/search-products
```

## Input

- `query` (string, required): Free-text search: a title, an author, a genre or an ISBN.
- `page` (integer, optional): Result page, 19 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the site's menu offers it: relevance (default), newest (year of publication), price_asc, price_desc, title_asc, title_desc, rating.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Casa del Libro products" do?

Search casadellibro.com (Spain) by free text: books, ebooks, audiobooks, comics and stationery. Returns one page of results as the site lists them (19 a page), with the site's sort orders: relevance, newest, price ascending or descending, title A-Z or Z-A, and rating. Each item gives its id, URL, name, authors, format, product type, price and the price before the discount in euros, picture, availability as the site writes it ("Con stock", "Preventa", "Agotado", "Descatalogado"), rating out of 5 and review count. An item that Casa del Libro no longer sells itself (out of print or sold out) shows no price: its price is null and its page lists other sellers. has_next_page is false on the last page; a search with no match returns an empty list. The site has no delivery place picker: prices and availability are those of Spain.

### How do I automatically search Casa del Libro products on casadellibro.com?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/search-products

### Is there a casadellibro.com API to search Casa del Libro products?

You do not need one. "Search Casa del Libro products" drives the real casadellibro.com pages in a browser, so it works whether or not casadellibro.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to casadellibro.com?

No. It only uses pages of casadellibro.com that are reachable without signing in.

### Does it change anything on casadellibro.com, or only read data?

It only reads. It looks things up on casadellibro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casadellibro.com/search-products
