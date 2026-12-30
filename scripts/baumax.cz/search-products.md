# Search Baumax.cz products

Automatically search Baumax.cz products on baumax.cz. Search the Czech DIY and furniture store Baumax.cz by free text (3 characters or more), or by a product code. Returns one page of 24 results: each product's id, name, URL, price in Czech crowns with its unit (piece, m2, pack), regular price and lowest price of the last 30 days when it is on offer, picture and badges (for example Akce or Výprodej), and whether it can be added to the cart online. Also returns the number of results and pages, and the categories and filters the site offers for this search: pass their ids back as category, filters and ranges. The filters appear once a category is chosen. Search results show no stock, delivery or rating: Get Baumax.cz product gives the stock and the delivery cost. A search with no match returns an empty list with the site's message. The site has no sort order for a search.

- Site: baumax.cz
- Address: `reduck/baumax.cz/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baumax.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baumax.cz/search-products
```

## Input

- `query` (string, required): Free-text search, in Czech (for example komoda), or a product code. The site needs 3 characters or more.
- `page` (integer, optional): Result page, 24 products a page. total_pages gives the last one. The site gives nothing for very high pages.
- `ranges` (array, optional): Number filters, by the id of their range from filters of a search in the same category (for example sirka-cm-453, the width in cm).
- `filters` (array, optional): Filter values, by their id from filters of a search in the same category (for example 180-1-mat).
- `category` (string, optional): Keep one category, by its id from categories (for example 2185-komody).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `message` (string | null, required): What the site says when nothing matches.
- `categories` (array, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of matches the site counts; it includes a few categories and articles beside the products.

## FAQ

### What does "Search Baumax.cz products" do?

Search the Czech DIY and furniture store Baumax.cz by free text (3 characters or more), or by a product code. Returns one page of 24 results: each product's id, name, URL, price in Czech crowns with its unit (piece, m2, pack), regular price and lowest price of the last 30 days when it is on offer, picture and badges (for example Akce or Výprodej), and whether it can be added to the cart online. Also returns the number of results and pages, and the categories and filters the site offers for this search: pass their ids back as category, filters and ranges. The filters appear once a category is chosen. Search results show no stock, delivery or rating: Get Baumax.cz product gives the stock and the delivery cost. A search with no match returns an empty list with the site's message. The site has no sort order for a search.

### How do I automatically search Baumax.cz products on baumax.cz?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/search-products

### Is there a baumax.cz API to search Baumax.cz products?

You do not need one. "Search Baumax.cz products" drives the real baumax.cz pages in a browser, so it works whether or not baumax.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, ranges, filters, category.

### What does it return?

It returns url, page, items, query, filters, message, categories, total_pages, has_next_page, total_results.

### Do I need to be logged in to baumax.cz?

No. It only uses pages of baumax.cz that are reachable without signing in.

### Does it change anything on baumax.cz, or only read data?

It only reads. It looks things up on baumax.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baumax.cz/search-products
