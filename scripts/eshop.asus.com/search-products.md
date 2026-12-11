# Search ASUS eShop products (US)

Automatically search ASUS eShop products (US) on eshop.asus.com. Search the products of the ASUS eShop of the United States (eshop.asus.com/us), where ASUS sells each exact configuration of a model under its part number. Returns one page of 12 results in items: product id, part number (sku), name, URL, image, price in USD and the higher price the card shows beside it with the text the page shows, the price label (Starting at for a product with several configurations), the options a configurable product offers, and the store's button; plus the total count, has_next_page, the filters the page offers with their counts, and related searches. Many cards of this store show no price: their price is null, and get-product reads it from the product page. A search by part number finds that configuration. The cards show no delivery or rating: those fields are null. A query with no match returns items empty.

- Site: eshop.asus.com
- Address: `reduck/eshop.asus.com/search-products`
- Updated: 2026-12-10 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eshop.asus.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eshop.asus.com/search-products
```

## Input

- `query` (string, required): Free-text search: a model (ProArt P16), a product name, or a part number (90NB17E1-M004E0).
- `page` (integer, optional): Result page, 12 products each. has_next_page says when to stop.
- `sort` (string, optional): The sort the store offers: relevance (default), price or name.
- `direction` (string, optional): The direction of the sort: asc or desc. Omit for the store's default.
- `filter_param` (string, optional): The param of a filter from filters, for example cat.
- `filter_value` (string, optional): The value of that filter, from filters.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `country` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_count` (integer | null, optional)
- `related_searches` (array, optional)

## FAQ

### What does "Search ASUS eShop products (US)" do?

Search the products of the ASUS eShop of the United States (eshop.asus.com/us), where ASUS sells each exact configuration of a model under its part number. Returns one page of 12 results in items: product id, part number (sku), name, URL, image, price in USD and the higher price the card shows beside it with the text the page shows, the price label (Starting at for a product with several configurations), the options a configurable product offers, and the store's button; plus the total count, has_next_page, the filters the page offers with their counts, and related searches. Many cards of this store show no price: their price is null, and get-product reads it from the product page. A search by part number finds that configuration. The cards show no delivery or rating: those fields are null. A query with no match returns items empty.

### How do I automatically search ASUS eShop products (US) on eshop.asus.com?

Ask an AI agent connected to Reduck to run reduck/eshop.asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eshop.asus.com/search-products

### Is there a eshop.asus.com API to search ASUS eShop products (US)?

You do not need one. "Search ASUS eShop products (US)" drives the real eshop.asus.com pages in a browser, so it works whether or not eshop.asus.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, direction, filter_param, filter_value.

### What does it return?

It returns url, page, items, query, country, filters, currency, total_count, has_next_page, related_searches.

### Do I need to be logged in to eshop.asus.com?

No. It only uses pages of eshop.asus.com that are reachable without signing in.

### Does it change anything on eshop.asus.com, or only read data?

It only reads. It looks things up on eshop.asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eshop.asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eshop.asus.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eshop.asus.com/search-products
