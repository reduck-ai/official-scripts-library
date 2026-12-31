# Search Chicco USA products

Automatically search Chicco USA products on chiccousa.com. Search the Chicco USA shop (chiccousa.com) by free text, with its sort orders and price range. Returns one page of 18 products: query, page, has_next_page, currency and items (id, url, name, price, price_text, list_price, coupon, promotions, currency, images, rating, review_count, and availability, condition, shipping_price, delivery and ships_to, which the shop's cards never show and are null). coupon gives the promotion lines of the card, such as a promo code to type at checkout; price never includes them. A query the shop sends to a category page (for example "stroller") returns the products its search matches. An empty items list means the shop found nothing. Prices are in US dollars; the shop names no delivery place.

- Site: chiccousa.com
- Address: `reduck/chiccousa.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chiccousa.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 18 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop: product-name-ascending, price-high-to-low, price-low-to-high or top-sellers. Default: the shop's relevance.
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Chicco USA products" do?

Search the Chicco USA shop (chiccousa.com) by free text, with its sort orders and price range. Returns one page of 18 products: query, page, has_next_page, currency and items (id, url, name, price, price_text, list_price, coupon, promotions, currency, images, rating, review_count, and availability, condition, shipping_price, delivery and ships_to, which the shop's cards never show and are null). coupon gives the promotion lines of the card, such as a promo code to type at checkout; price never includes them. A query the shop sends to a category page (for example "stroller") returns the products its search matches. An empty items list means the shop found nothing. Prices are in US dollars; the shop names no delivery place.

### How do I automatically search Chicco USA products on chiccousa.com?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/search-products

### Is there a chiccousa.com API to search Chicco USA products?

You do not need one. "Search Chicco USA products" drives the real chiccousa.com pages in a browser, so it works whether or not chiccousa.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min.

### What does it return?

It returns page, items, query, currency, has_next_page.

### Do I need to be logged in to chiccousa.com?

No. It only uses pages of chiccousa.com that are reachable without signing in.

### Does it change anything on chiccousa.com, or only read data?

It only reads. It looks things up on chiccousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chiccousa.com/search-products
