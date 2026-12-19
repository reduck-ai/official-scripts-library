# Get Advance Auto Parts product

Automatically get Advance Auto Parts product on advanceautoparts.com. Get one Advance Auto Parts (advanceautoparts.com) product by its product id or product link: name with brand, part number, category path, description, warranty, specifications, pictures, rating, review count, recommendation percent, price, the price before a sale and the list price in US dollars, the home delivery stock line (Standard Delivery Available or Out of Stock) and quantity, and whether it ships to home or can be picked up in store. Prices are the site's prices for a visitor with no store chosen. An unknown product id is refused with an error.

- Site: advanceautoparts.com
- Address: `reduck/advanceautoparts.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/advanceautoparts.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product
```

## Input

- `product` (string, required): Advance Auto Parts product id (for example 12068292, the product_id of Search Advance Auto Parts products) or a product link that ends in <id>-P.

## Output

- `url` (string, required)
- `name` (string, required): The brand and the product's name, as the page writes them.
- `price` (number | null, required): The price to pay, in US dollars.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5; null when no one rated it.
- `currency` (string | null, required): USD, or null when there is no price.
- `delivery` (string | null, required): Null: not read yet.
- `condition` (string | null, required): Null: the site sells new parts and states no condition.
- `product_id` (string, required): The id that Get Advance Auto Parts product takes.
- `availability` (string | null, required): The home delivery stock line, as the page writes it: Standard Delivery Available or Out of Stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the site states home delivery as free over a basket minimum only.
- `brand` (string | null, optional)
- `hazmat` (boolean | null, optional)
- `weight` (number | null, optional)
- `on_sale` (boolean | null, optional)
- `category` (string | null, optional)
- `warranty` (string | null, optional)
- `list_price` (number | null, optional): The manufacturer's list price.
- `price_type` (string | null, optional): The kind of price, as the site's data names it, for example CLEARANCE_NATIONAL.
- `core_charge` (number | null, optional)
- `description` (string | null, optional): As the site writes it, with its HTML.
- `part_number` (string | null, optional)
- `sale_percent` (number | null, optional): The percent off the page shows, for example 90.
- `ship_to_home` (boolean | null, optional)
- `store_pickup` (boolean | null, optional)
- `category_path` (array, optional)
- `regular_price` (number | null, optional): The price before the sale, which the page strikes through.
- `specifications` (array, optional)
- `home_delivery_quantity` (integer | null, optional)
- `recommendation_percent` (number | null, optional)

## FAQ

### What does "Get Advance Auto Parts product" do?

Get one Advance Auto Parts (advanceautoparts.com) product by its product id or product link: name with brand, part number, category path, description, warranty, specifications, pictures, rating, review count, recommendation percent, price, the price before a sale and the list price in US dollars, the home delivery stock line (Standard Delivery Available or Out of Stock) and quantity, and whether it ships to home or can be picked up in store. Prices are the site's prices for a visitor with no store chosen. An unknown product id is refused with an error.

### How do I automatically get Advance Auto Parts product on advanceautoparts.com?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product

### Is there a advanceautoparts.com API to get Advance Auto Parts product?

You do not need one. "Get Advance Auto Parts product" drives the real advanceautoparts.com pages in a browser, so it works whether or not advanceautoparts.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, hazmat, images, rating, weight, on_sale, category, currency, delivery, warranty, condition, list_price, price_type, product_id, core_charge, description, part_number, availability, review_count, sale_percent, ship_to_home, store_pickup, category_path, regular_price, shipping_price, specifications, home_delivery_quantity, recommendation_percent.

### Do I need to be logged in to advanceautoparts.com?

No. It only uses pages of advanceautoparts.com that are reachable without signing in.

### Does it change anything on advanceautoparts.com, or only read data?

It only reads. It looks things up on advanceautoparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/advanceautoparts.com/get-product
