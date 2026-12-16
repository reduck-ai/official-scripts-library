# Search smartport.de products

Automatically search smartport.de products on smartport.de. Searches the German smartport store (smartport.de opens it at smartport.com/en-de) by free-text query, with the sort the site offers (relevance, price ascending, price descending) and its In stock only filter, and returns up to limit offers in page order: title, link, variant id, condition, badges, price and price before a discount in EUR, and picture. The site shows all the results of a search on one page, and one product can show several offers (storage, colour, condition): product_count is the number of products the page says match, result_count the number of offers. A query with no match returns items empty.

- Site: smartport.de
- Address: `reduck/smartport.de/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `sort` (string, optional): The sort the site offers: relevance, price-asc (price ascending) or price-desc (price descending).
- `limit` (integer, optional): The most products to return. The site shows all the results of a search on one page.
- `in_stock` (boolean, optional): Keep only the products in stock, with the site's own In stock only filter.

## Output

- `url` (string, required)
- `items` (array, required): The offers of the search in page order. Each card is one offer of a product (a storage, a colour and a condition). Empty when nothing matches.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `result_count` (integer, optional): The number of offer cards the search page shows, before the limit.
- `product_count` (integer, optional): The number of products the search page says match. One product can show several offers (cards).

## FAQ

### What does "Search smartport.de products" do?

Searches the German smartport store (smartport.de opens it at smartport.com/en-de) by free-text query, with the sort the site offers (relevance, price ascending, price descending) and its In stock only filter, and returns up to limit offers in page order: title, link, variant id, condition, badges, price and price before a discount in EUR, and picture. The site shows all the results of a search on one page, and one product can show several offers (storage, colour, condition): product_count is the number of products the page says match, result_count the number of offers. A query with no match returns items empty.

### How do I automatically search smartport.de products on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/search-products

### Is there a smartport.de API to search smartport.de products?

You do not need one. "Search smartport.de products" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, in_stock.

### What does it return?

It returns url, items, query, currency, result_count, product_count.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It only reads. It looks things up on smartport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/search-products
