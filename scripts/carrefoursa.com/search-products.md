# Search CarrefourSA products

Automatically search CarrefourSA products on carrefoursa.com. Search CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) by free text, with the site's sort by price and its filters: category, brand and price range, whose values each answer lists in categories, brands and price_ranges. Returns one page of results (up to 40) with their id, link, name, brand, price in Turkish lira, picture and badges, and the total. price is what every shopper can pay. member_price is the lower price with the shop's loyalty card, with the page's words in member_price_label: the price sort and range use it. coupon is a campaign with a condition, in the page's words: a lower price that asks for other purchases ("175.00 TL: 50 TL ve üzeri alışverişe") or several units ("2 al 1 öde"). A product whose name ends in "kg" is priced per kilogram. Prices are those of the online store the site gives a visitor with no delivery place: it asks to sign in to choose one, so ships_to is null. A search with few matches also gives related products, as the site does, and sponsored placements are left out. Cards show no stock, delivery or rating. Texts are in Turkish.

- Site: carrefoursa.com
- Address: `reduck/carrefoursa.com/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefoursa.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): relevance is the site's own order.
- `brand` (string, optional)
- `limit` (integer, optional)
- `category` (string, optional)
- `max_price` (number, optional)
- `min_price` (number, optional)

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `brands` (array, optional)
- `categories` (array, optional)
- `price_ranges` (array, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search CarrefourSA products" do?

Search CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) by free text, with the site's sort by price and its filters: category, brand and price range, whose values each answer lists in categories, brands and price_ranges. Returns one page of results (up to 40) with their id, link, name, brand, price in Turkish lira, picture and badges, and the total. price is what every shopper can pay. member_price is the lower price with the shop's loyalty card, with the page's words in member_price_label: the price sort and range use it. coupon is a campaign with a condition, in the page's words: a lower price that asks for other purchases ("175.00 TL: 50 TL ve üzeri alışverişe") or several units ("2 al 1 öde"). A product whose name ends in "kg" is priced per kilogram. Prices are those of the online store the site gives a visitor with no delivery place: it asks to sign in to choose one, so ships_to is null. A search with few matches also gives related products, as the site does, and sponsored placements are left out. Cards show no stock, delivery or rating. Texts are in Turkish.

### How do I automatically search CarrefourSA products on carrefoursa.com?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/search-products

### Is there a carrefoursa.com API to search CarrefourSA products?

You do not need one. "Search CarrefourSA products" drives the real carrefoursa.com pages in a browser, so it works whether or not carrefoursa.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, limit, category, max_price, min_price.

### What does it return?

It returns page, items, query, brands, categories, price_ranges, has_next_page, total_results.

### Do I need to be logged in to carrefoursa.com?

No. It only uses pages of carrefoursa.com that are reachable without signing in.

### Does it change anything on carrefoursa.com, or only read data?

It only reads. It looks things up on carrefoursa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefoursa.com/search-products
