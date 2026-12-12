# Search outdoorshop.de products

Automatically search outdoorshop.de products on outdoorshop.de. Searches the Adventure Company outdoor shop (www.outdoorshop.de, Germany) and returns one page of products (60 at most, or limit): id, link, brand, name, picture, price in EUR, the manufacturer's recommended price (UVP) and discount badge when the product is reduced, and the New badge; with the number of results and pages. Sort by newest, title or price (the site's search has no other filter). Pass next_cursor back as cursor for the next page.

- Site: outdoorshop.de
- Address: `reduck/outdoorshop.de/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/outdoorshop.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/search-products
```

## Input

- `query` (string, required): Words to search, for example rucksack or Deuter.
- `sort` (string, optional): The order of the results: newest first, title or price. The shop keeps the last order of a browser, so give it on each call.
- `limit` (integer, optional): How many products of the page to return.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first page.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the search finds, all pages together.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `page_count` (integer, optional)

## FAQ

### What does "Search outdoorshop.de products" do?

Searches the Adventure Company outdoor shop (www.outdoorshop.de, Germany) and returns one page of products (60 at most, or limit): id, link, brand, name, picture, price in EUR, the manufacturer's recommended price (UVP) and discount badge when the product is reduced, and the New badge; with the number of results and pages. Sort by newest, title or price (the site's search has no other filter). Pass next_cursor back as cursor for the next page.

### How do I automatically search outdoorshop.de products on outdoorshop.de?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/search-products

### Is there a outdoorshop.de API to search outdoorshop.de products?

You do not need one. "Search outdoorshop.de products" drives the real outdoorshop.de pages in a browser, so it works whether or not outdoorshop.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor.

### What does it return?

It returns url, items, query, total, page_count, next_cursor.

### Do I need to be logged in to outdoorshop.de?

No. It only uses pages of outdoorshop.de that are reachable without signing in.

### Does it change anything on outdoorshop.de, or only read data?

It only reads. It looks things up on outdoorshop.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/outdoorshop.de/search-products
