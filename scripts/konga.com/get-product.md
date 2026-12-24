# Get Konga product

Automatically get Konga product on konga.com. Read one konga.com (Nigeria) product from its URL or its SKU: name, brand, price and price before a discount in naira, discount badge, pictures, stock, seller with its ratings, the product's rating and the reviews on its page, categories, specifications, description, warranty, the states it ships next day to, the delivery options Konga marks (free shipping, pay on delivery, pickup, express) and its variants. A link that leads to no product fails with cause "not_found".

- Site: konga.com
- Address: `reduck/konga.com/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/konga.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/konga.com/get-product
```

## Input

- `sku` (string, optional): The product's SKU (Product Code), for example 7006365. Used when url is not given.
- `url` (string, optional): The product's konga.com URL, as search-products returns it (https://www.konga.com/product/<slug>-<sku>).

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the delivery time the page gives is the same text for every product.
- `ships_to` (null, required): Null: Konga names no place for its delivery; it is one promise for all of Nigeria.
- `condition` (string | null, required): Null: Konga states no condition apart from the name ("Renewed").
- `availability` (string | null, required): Null: the page shows no stock line; in_stock gives Konga's stock flag.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when Konga marks the product as free shipping; else null, as the price of delivery depends on the address chosen at checkout.
- `brand` (string | null, optional)
- `pickup` (boolean, optional)
- `seller` (object | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `warranty` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `free_shipping` (boolean, optional)
- `specifications` (array, optional)
- `stock_quantity` (integer | null, optional)
- `pay_on_delivery` (boolean, optional)
- `description_html` (string | null, optional)
- `express_delivery` (boolean, optional)
- `variant_attributes` (array, optional)
- `next_day_delivery_in` (array, optional)

## FAQ

### What does "Get Konga product" do?

Read one konga.com (Nigeria) product from its URL or its SKU: name, brand, price and price before a discount in naira, discount badge, pictures, stock, seller with its ratings, the product's rating and the reviews on its page, categories, specifications, description, warranty, the states it ships next day to, the delivery options Konga marks (free shipping, pay on delivery, pickup, express) and its variants. A link that leads to no product fails with cause "not_found".

### How do I automatically get Konga product on konga.com?

Ask an AI agent connected to Reduck to run reduck/konga.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/get-product

### Is there a konga.com API to get Konga product?

You do not need one. "Get Konga product" drives the real konga.com pages in a browser, so it works whether or not konga.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, price, images, pickup, rating, seller, reviews, currency, delivery, in_stock, ships_to, variants, warranty, condition, categories, list_price, availability, review_count, free_shipping, shipping_price, specifications, stock_quantity, pay_on_delivery, description_html, express_delivery, variant_attributes, next_day_delivery_in.

### Do I need to be logged in to konga.com?

No. It only uses pages of konga.com that are reachable without signing in.

### Does it change anything on konga.com, or only read data?

It only reads. It looks things up on konga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/konga.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/konga.com/get-product
