# Search AO.com products

Automatically search AO.com products on ao.com. Search AO.com (UK electricals) by free text, with AO's sort orders, page size and paging. AO often answers a search with the matching category page (for example "fridge freezer" opens Fridge Freezers), or with one product; the products of that page are returned, with its URL. Returns url, title, total, has_next_page, the sort options the page offers, currency (GBP) and items: id, url, name, brand, price (non-member price), list_price with its label (Was or RRP), member_price (AO member price), coupon (the promotions that need a discount code, with their condition and code), promotion_badges, images, availability, rating, review_count, shipping_price and delivery (the first delivery line), price_with_delivery, energy_rating, features, category and colour. AO's listings take no place, so ships_to is null and delivery is AO's earliest date in the UK: get-product takes a postcode. An empty items list means AO said it found nothing.

- Site: ao.com
- Address: `reduck/ao.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ao.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ao.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in AO's search box.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): A sort key from sort_options of an earlier call, for example productstate,aol_saleincvat (price low to high) or productstate,-numbersold (most popular). Omit for AO's default order.
- `page_size` (integer, optional): Products per page, as AO offers: 12, 30 or 60.

## Output

- `url` (string, required): The page AO answered with: a search page or a category page.
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `page_size` (integer | null, optional)
- `sort_options` (array, optional)

## FAQ

### What does "Search AO.com products" do?

Search AO.com (UK electricals) by free text, with AO's sort orders, page size and paging. AO often answers a search with the matching category page (for example "fridge freezer" opens Fridge Freezers), or with one product; the products of that page are returned, with its URL. Returns url, title, total, has_next_page, the sort options the page offers, currency (GBP) and items: id, url, name, brand, price (non-member price), list_price with its label (Was or RRP), member_price (AO member price), coupon (the promotions that need a discount code, with their condition and code), promotion_badges, images, availability, rating, review_count, shipping_price and delivery (the first delivery line), price_with_delivery, energy_rating, features, category and colour. AO's listings take no place, so ships_to is null and delivery is AO's earliest date in the UK: get-product takes a postcode. An empty items list means AO said it found nothing.

### How do I automatically search AO.com products on ao.com?

Ask an AI agent connected to Reduck to run reduck/ao.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/search-products

### Is there a ao.com API to search AO.com products?

You do not need one. "Search AO.com products" drives the real ao.com pages in a browser, so it works whether or not ao.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, page_size.

### What does it return?

It returns url, page, items, query, title, total, currency, page_size, sort_options, has_next_page.

### Do I need to be logged in to ao.com?

No. It only uses pages of ao.com that are reachable without signing in.

### Does it change anything on ao.com, or only read data?

It only reads. It looks things up on ao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ao.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ao.com/search-products
