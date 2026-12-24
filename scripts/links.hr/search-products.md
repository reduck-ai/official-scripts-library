# Search links.hr products

Automatically search links.hr products on links.hr. Search the Links (links.hr) Croatian electronics shop by free text, with its sort order, page size and price range. Returns one page of results: each product's name, URL, Links code (sku), product id, price and price before the discount in euros, the earlier reference price the card shows with its label ("Cijena na 10.9.2026:"), the discount badge, stickers, pictures and like count. Cards show no stock, rating or delivery: those fields are null; Get links.hr product gives them. has_next_page says whether a next page exists. A search with no match returns an empty list with the shop's message.

- Site: links.hr
- Address: `reduck/links.hr/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/links.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/links.hr/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: position (the shop's default), name_asc, name_desc, price_asc, price_desc, newest (Kreirano).
- `page_size` (integer, optional): Results per page, as the shop offers it.
- `price_max` (number, optional): Maximum price in euros. Give price_min too.
- `price_min` (number, optional): Minimum price in euros. Give price_max too.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `no_result_message` (string | null, optional)

## FAQ

### What does "Search links.hr products" do?

Search the Links (links.hr) Croatian electronics shop by free text, with its sort order, page size and price range. Returns one page of results: each product's name, URL, Links code (sku), product id, price and price before the discount in euros, the earlier reference price the card shows with its label ("Cijena na 10.9.2026:"), the discount badge, stickers, pictures and like count. Cards show no stock, rating or delivery: those fields are null; Get links.hr product gives them. has_next_page says whether a next page exists. A search with no match returns an empty list with the shop's message.

### How do I automatically search links.hr products on links.hr?

Ask an AI agent connected to Reduck to run reduck/links.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/search-products

### Is there a links.hr API to search links.hr products?

You do not need one. "Search links.hr products" drives the real links.hr pages in a browser, so it works whether or not links.hr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, page_size, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, has_next_page, no_result_message.

### Do I need to be logged in to links.hr?

No. It only uses pages of links.hr that are reachable without signing in.

### Does it change anything on links.hr, or only read data?

It only reads. It looks things up on links.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/links.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/links.hr/search-products
