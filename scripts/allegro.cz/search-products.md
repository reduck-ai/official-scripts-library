# Search Allegro.cz products

Automatically search Allegro.cz products on allegro.cz. Search Allegro Czechia (allegro.cz) offers by free-text query, with Allegro's own filters: category, sort order, price range in koruna, condition and free delivery. Returns one page of results: query, page, total_results, last_page, has_next_page and items (product_id, catalog_product_id, name, url, price, coupon, list_price, list_price_label, discount_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, ships_to, free_delivery, promoted, sponsored). Prices are in Czech koruna (CZK), text in Czech; price is without the coupon, and coupon is the text of the coupon the card shows, null when it shows none. delivery is the card's delivery line, ships_to the delivery country (Allegro.cz delivers to Czechia only), and list_price the struck-through lowest price of the 30 days before a cut. product_id is the offer number that Get Allegro.cz product takes. Results include promoted and sponsored offers, marked as such. Allegro often answers a query that matches nothing exactly with loosely related offers; when it finds none, items is empty. has_next_page is false on the last page.

- Site: allegro.cz
- Address: `reduck/allegro.cz/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegro.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegro.cz/search-products
```

## Input

- `query` (string, required): Free-text search query, in Czech or English.
- `page` (integer, optional): Result page. last_page in the result says how far Allegro goes.
- `sort` (string, optional): Sort order: relevance (Allegro's default), price_asc, price_desc, price_with_delivery_asc, price_with_delivery_desc, popularity, newest.
- `condition` (string, optional): Item condition.
- `price_max` (number, optional): Maximum price in koruna.
- `price_min` (number, optional): Minimum price in koruna.
- `category_id` (string, optional): Allegro category id, as in the category_path ids of Get Allegro.cz product or the number at the end of an allegro.cz/kategorie/ link.
- `free_delivery` (boolean, optional): Only offers with free delivery.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `last_page` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `currency` (string | null, optional)

## FAQ

### What does "Search Allegro.cz products" do?

Search Allegro Czechia (allegro.cz) offers by free-text query, with Allegro's own filters: category, sort order, price range in koruna, condition and free delivery. Returns one page of results: query, page, total_results, last_page, has_next_page and items (product_id, catalog_product_id, name, url, price, coupon, list_price, list_price_label, discount_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, ships_to, free_delivery, promoted, sponsored). Prices are in Czech koruna (CZK), text in Czech; price is without the coupon, and coupon is the text of the coupon the card shows, null when it shows none. delivery is the card's delivery line, ships_to the delivery country (Allegro.cz delivers to Czechia only), and list_price the struck-through lowest price of the 30 days before a cut. product_id is the offer number that Get Allegro.cz product takes. Results include promoted and sponsored offers, marked as such. Allegro often answers a query that matches nothing exactly with loosely related offers; when it finds none, items is empty. has_next_page is false on the last page.

### How do I automatically search Allegro.cz products on allegro.cz?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/search-products

### Is there a allegro.cz API to search Allegro.cz products?

You do not need one. "Search Allegro.cz products" drives the real allegro.cz pages in a browser, so it works whether or not allegro.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, condition, price_max, price_min, category_id, free_delivery.

### What does it return?

It returns url, page, items, query, currency, last_page, has_next_page, total_results.

### Do I need to be logged in to allegro.cz?

No. It only uses pages of allegro.cz that are reachable without signing in.

### Does it change anything on allegro.cz, or only read data?

It only reads. It looks things up on allegro.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegro.cz/search-products
