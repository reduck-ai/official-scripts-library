# Search ANA Mall products

Automatically search ANA Mall products on ana.co.jp. Search ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan, by free text, with the mall's sort orders and filters: category, brand, attributes, price, products on sale, new or used, free delivery, fast delivery, coupon, bonus miles, minimum rating, and products out of stock. Returns one page of about 200 products (limit keeps the first ones): id and link (Get ANA Mall product takes both), name, price in yen, regular price and discount label when on sale, picture, rating, shop, free-delivery line, used label, coupon and whether the result is sponsored. Also gives the total, whether another page follows, and the categories, brands and attributes the mall offers for this search, with the values to pass back. prefecture is the place of delivery (Tokyo by default): it decides which products have free delivery. Results show no stock line and no review count: Get ANA Mall product gives them. A page after the last one gives an empty list. No match gives an empty list with the mall's message. Texts are in Japanese, so search in Japanese for the best results.

- Site: ana.co.jp
- Address: `reduck/ana.co.jp/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ana.co.jp/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/search-products
```

## Input

- `query` (string, required): Words to search for, best in Japanese (スーツケース).
- `page` (integer, optional): Result page, about 200 products each. has_next_page says when to stop.
- `sort` (string, optional): The mall's sort orders.
- `limit` (integer, optional): How many products of the page to return, from the first.
- `brands` (array, optional): Brand values, from brands of an earlier search.
- `on_sale` (boolean, optional): Only the products below their regular price.
- `condition` (string, optional): Only new or only used products.
- `price_max` (integer, optional): In yen.
- `price_min` (integer, optional): In yen.
- `attributes` (array, optional): Attribute values (colour, size, feature), from attributes of an earlier search.
- `categories` (array, optional): Category values, from categories of an earlier search.
- `has_coupon` (boolean, optional): Only products with a coupon.
- `min_rating` (string, optional)
- `prefecture` (string, optional): Prefecture of Japan to deliver to, as the mall lists them.
- `fast_delivery` (string, optional): Products delivered the next day, or within 2 days, when ordered now.
- `free_shipping` (string, optional): always: delivery is free. from_3000_yen, from_5000_yen: also the products whose delivery is free from an order of that amount.
- `min_miles_ratio` (string, optional): Products that earn at least 2 or 3 times the miles.
- `include_out_of_stock` (boolean, optional): Also list products out of stock. The results do not mark them.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `brands` (array, required)
- `message` (string | null, required): The mall's message when nothing matches.
- `currency` (string, required)
- `attributes` (array, required)
- `categories` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `heading` (string | null, optional): The heading of the results, with the filters applied, as the mall writes it.

## FAQ

### What does "Search ANA Mall products" do?

Search ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan, by free text, with the mall's sort orders and filters: category, brand, attributes, price, products on sale, new or used, free delivery, fast delivery, coupon, bonus miles, minimum rating, and products out of stock. Returns one page of about 200 products (limit keeps the first ones): id and link (Get ANA Mall product takes both), name, price in yen, regular price and discount label when on sale, picture, rating, shop, free-delivery line, used label, coupon and whether the result is sponsored. Also gives the total, whether another page follows, and the categories, brands and attributes the mall offers for this search, with the values to pass back. prefecture is the place of delivery (Tokyo by default): it decides which products have free delivery. Results show no stock line and no review count: Get ANA Mall product gives them. A page after the last one gives an empty list. No match gives an empty list with the mall's message. Texts are in Japanese, so search in Japanese for the best results.

### How do I automatically search ANA Mall products on ana.co.jp?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/search-products

### Is there a ana.co.jp API to search ANA Mall products?

You do not need one. "Search ANA Mall products" drives the real ana.co.jp pages in a browser, so it works whether or not ana.co.jp offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands, on_sale, condition, price_max, price_min, attributes, categories, has_coupon, min_rating, prefecture, fast_delivery, free_shipping, min_miles_ratio, include_out_of_stock.

### What does it return?

It returns url, page, items, query, brands, heading, message, currency, attributes, categories, has_next_page, total_results.

### Do I need to be logged in to ana.co.jp?

No. It only uses pages of ana.co.jp that are reachable without signing in.

### Does it change anything on ana.co.jp, or only read data?

It only reads. It looks things up on ana.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ana.co.jp/search-products
