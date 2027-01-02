# Search Audio-Technica US products

Automatically search Audio-Technica US products on audio-technica.com. Search the products of the Audio-Technica US store (audio-technica.com/en-us) by free-text query, with the store's filters (color, price range, in stock only) and sort orders (relevance, price, name). Returns one page of results as the store loads them (up to 96 products a page), cut to limit, plus the total count and whether a next page exists. Each product has its SKU, name, URL, picture, price, price before discount, currency, stock line, and the delivery option with its price and date. price is the one the result shows: when the product's own page asks another, product_page_price gives it. Stock line and delivery are null for a product with options, as they depend on the option: Get Audio-Technica US product gives them, with the rating, which results do not show. Discontinued products come last, with availability Discontinued and often no price. zipCode sets the US ZIP code to deliver to; ships_to is the place as the shop names it. The US store delivers in the United States only. A query that matches nothing returns an empty items list with total_count 0.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/search-products`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example a model (ATH-M50x) or a kind of product (turntable).
- `page` (integer, optional): Result page, of up to 96 products each, as the store loads them. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant, the store's default), price_ASC (price, low to high), price_DESC (price, high to low), name_ASC, name_DESC (product name). Discontinued products come last in any order.
- `color` (string, optional): Keep the products of this color, by its name as the store writes it (for example Black, White, Blue).
- `limit` (integer, optional): The most products to return from the page.
- `zipCode` (string, optional): US ZIP code to deliver to, for example 10001. It sets shipping_price, delivery and delivery_date. Omit it to keep the place the store infers from the browser's address: ships_to says which.
- `in_stock` (boolean, optional): True to keep the products the store's filter counts as in stock.
- `price_max` (number, optional): Maximum price in US dollars. Give it with price_min.
- `price_min` (number, optional): Minimum price in US dollars. Give it with price_max.

## Output

- `url` (string, required): The store's search page for these filters and this sort.
- `page` (integer, required)
- `items` (array, required): The products of the page, in the page's order: discontinued products last.
- `query` (string, required)
- `total_count` (integer, required): The number of products that match, over all pages.
- `has_next_page` (boolean, required)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Audio-Technica US products" do?

Search the products of the Audio-Technica US store (audio-technica.com/en-us) by free-text query, with the store's filters (color, price range, in stock only) and sort orders (relevance, price, name). Returns one page of results as the store loads them (up to 96 products a page), cut to limit, plus the total count and whether a next page exists. Each product has its SKU, name, URL, picture, price, price before discount, currency, stock line, and the delivery option with its price and date. price is the one the result shows: when the product's own page asks another, product_page_price gives it. Stock line and delivery are null for a product with options, as they depend on the option: Get Audio-Technica US product gives them, with the rating, which results do not show. Discontinued products come last, with availability Discontinued and often no price. zipCode sets the US ZIP code to deliver to; ships_to is the place as the shop names it. The US store delivers in the United States only. A query that matches nothing returns an empty items list with total_count 0.

### How do I automatically search Audio-Technica US products on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/search-products

### Is there a audio-technica.com API to search Audio-Technica US products?

You do not need one. "Search Audio-Technica US products" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, color, limit, zipCode, in_stock, price_max, price_min.

### What does it return?

It returns url, page, items, query, total_count, total_pages, has_next_page.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It only reads. It looks things up on audio-technica.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/search-products
