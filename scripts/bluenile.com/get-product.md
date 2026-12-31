# Get Blue Nile jewelry product

Automatically get Blue Nile jewelry product on bluenile.com. Read one Blue Nile jewelry product from its page URL (as Search Blue Nile jewelry returns it): its id, SKU, name, description, price paid now, price before the discount and discount label, pictures, metal, the ship-by date the page shows, rating and review count. Prices are in US dollars. A URL that Blue Nile does not know fails with a clear error.

- Site: bluenile.com
- Address: `reduck/bluenile.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bluenile.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bluenile.com/get-product
```

## Input

- `url` (string, required): The product's page on www.bluenile.com, for example https://www.bluenile.com/jewelry/earrings/sapphire-stud-earrings-in-18k-white-gold-5mm-item-194249.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: Blue Nile's product page shows no coupon or code to apply; a reduced price is already in price.
- `images` (array, required)
- `rating` (number | null, required)
- `item_id` (integer, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null in this version: the delivery offer line is not read yet.
- `ships_to` (string | null, required): Null: Blue Nile names no delivery place; its prices and delivery are one promise for the United States.
- `condition` (string | null, required): Null: Blue Nile sells new items and states no condition.
- `availability` (string | null, required): The ship-by date the page shows, as it writes it, for example "Friday, December 18".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null in this version: the delivery offer line is not read yet.
- `sku` (string | null, optional)
- `metal` (string | null, optional)
- `status` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `discount_label` (string | null, optional)

## FAQ

### What does "Get Blue Nile jewelry product" do?

Read one Blue Nile jewelry product from its page URL (as Search Blue Nile jewelry returns it): its id, SKU, name, description, price paid now, price before the discount and discount label, pictures, metal, the ship-by date the page shows, rating and review count. Prices are in US dollars. A URL that Blue Nile does not know fails with a clear error.

### How do I automatically get Blue Nile jewelry product on bluenile.com?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/get-product

### Is there a bluenile.com API to get Blue Nile jewelry product?

You do not need one. "Get Blue Nile jewelry product" drives the real bluenile.com pages in a browser, so it works whether or not bluenile.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, metal, price, coupon, images, rating, status, item_id, currency, delivery, ships_to, condition, list_price, description, availability, product_type, review_count, discount_label, shipping_price.

### Do I need to be logged in to bluenile.com?

No. It only uses pages of bluenile.com that are reachable without signing in.

### Does it change anything on bluenile.com, or only read data?

It only reads. It looks things up on bluenile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bluenile.com/get-product
