# Get Clicks product

Automatically get Clicks product on clicks.co.za. Fetch one product page of Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, by its URL or its product ID. Returns name, brand, price in rand, coupon, list_price, promotions with their conditions and end date, stock line, delivery and store pick-up lines, pictures, rating, review count and every review, other variants and pack sizes with their URLs, breadcrumb, description, attributes, how to use and ingredients. price is the price the page shows, with a promotion already in it when it lowers the price of one item. coupon is what the shopper must do to pay less than price, in the page's words: buy several, such as 3 for 2, or have a ClubCard. list_price is the regular price of a reduced product, which the site holds in its data but does not draw. shipping_price is null because delivery is free above an order amount: delivery gives the cost and that amount. A scheduled medicine is sold in the app and in store only: it has no delivery line, and availability says where to collect it. A product that does not exist fails with a not_found error.

- Site: clicks.co.za
- Address: `reduck/clicks.co.za/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clicks.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/get-product
```

## Input

- `product` (string, required): The product's URL on clicks.co.za, or its Clicks product ID, for example 997874.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: buy several ("Buy 5 Bioplus 10ml Sachets for 29.99") or have a ClubCard ("ClubCard customers instantly get 10% off"). Several are separated by "; ". Null when there is none, or when the offer is already in price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required)
- `list_price` (number | null, required): The regular price of a reduced product, from the site's data. Null when the product is not reduced.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `ebucks` (integer | null, optional)
- `pickup` (string | null, optional)
- `reviews` (array | null, optional): Null when the reviews could not be read.
- `variants` (array, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `pack_sizes` (array, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `purchase_note` (string | null, optional): What the page says about where a scheduled medicine is sold.

## FAQ

### What does "Get Clicks product" do?

Fetch one product page of Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, by its URL or its product ID. Returns name, brand, price in rand, coupon, list_price, promotions with their conditions and end date, stock line, delivery and store pick-up lines, pictures, rating, review count and every review, other variants and pack sizes with their URLs, breadcrumb, description, attributes, how to use and ingredients. price is the price the page shows, with a promotion already in it when it lowers the price of one item. coupon is what the shopper must do to pay less than price, in the page's words: buy several, such as 3 for 2, or have a ClubCard. list_price is the regular price of a reduced product, which the site holds in its data but does not draw. shipping_price is null because delivery is free above an order amount: delivery gives the cost and that amount. A scheduled medicine is sold in the app and in store only: it has no delivery line, and availability says where to collect it. A product that does not exist fails with a not_found error.

### How do I automatically get Clicks product on clicks.co.za?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/get-product

### Is there a clicks.co.za API to get Clicks product?

You do not need one. "Get Clicks product" drives the real clicks.co.za pages in a browser, so it works whether or not clicks.co.za offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, coupon, ebucks, images, pickup, rating, reviews, currency, delivery, ships_to, variants, condition, attributes, breadcrumb, list_price, pack_sizes, promotions, description, availability, review_count, purchase_note, shipping_price.

### Do I need to be logged in to clicks.co.za?

No. It only uses pages of clicks.co.za that are reachable without signing in.

### Does it change anything on clicks.co.za, or only read data?

It only reads. It looks things up on clicks.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clicks.co.za/get-product
