# Get a Beymen product

Automatically get a Beymen product on beymen.com. Read one product of beymen.com (Türkiye) from its URL, as search-products returns it: name, brand, price, list_price and discount when the page strikes a price through, coupon (the campaign price the page shows, for The One members, a bank card or 2 or more items, with its conditions), promotions (each campaign with its price and end date), currency (TRY), the gallery's images, availability (the estimated dispatch line, "Tahmini Kargoya Teslim …", or the out-of-stock state), sizes with their stock, colour and other colours, seller, description, product code and category. Beymen shows no rating and no delivery price on its products: those fields are null. A link that opens another product is refused with the product it went to. Beymen delivers within Türkiye only and has no place picker.

- Site: beymen.com
- Address: `reduck/beymen.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beymen.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beymen.com/get-product
```

## Input

- `url` (string, required): The product's page, e.g. https://www.beymen.com/tr/p_beymen-collection-siyah-yun-dis-gomlek_1840757, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, without any campaign, in TRY.
- `images` (array, required)
- `currency` (string | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `coupon` (string | null, optional): The campaign price the page shows (a membership, a bank card or a multi-buy offer) with its conditions. Null when none.
- `rating` (number | null, optional): Null: Beymen shows no rating.
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): Null: the page shows a dispatch estimate (in availability), not a delivery line.
- `discount` (string | null, optional): The discount rate the page shows, e.g. -%30.
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional): The price the page strikes through.
- `promotions` (array, optional)
- `description` (string | null, optional)
- `size_system` (string | null, optional)
- `availability` (string | null, optional)
- `other_colors` (array, optional)
- `product_code` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the page shows no delivery price.

## FAQ

### What does "Get a Beymen product" do?

Read one product of beymen.com (Türkiye) from its URL, as search-products returns it: name, brand, price, list_price and discount when the page strikes a price through, coupon (the campaign price the page shows, for The One members, a bank card or 2 or more items, with its conditions), promotions (each campaign with its price and end date), currency (TRY), the gallery's images, availability (the estimated dispatch line, "Tahmini Kargoya Teslim …", or the out-of-stock state), sizes with their stock, colour and other colours, seller, description, product code and category. Beymen shows no rating and no delivery price on its products: those fields are null. A link that opens another product is refused with the product it went to. Beymen delivers within Türkiye only and has no place picker.

### How do I automatically get a Beymen product on beymen.com?

Ask an AI agent connected to Reduck to run reduck/beymen.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/get-product

### Is there a beymen.com API to get a Beymen product?

You do not need one. "Get a Beymen product" drives the real beymen.com pages in a browser, so it works whether or not beymen.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, coupon, images, rating, seller, category, currency, delivery, discount, in_stock, ships_to, condition, list_price, promotions, description, size_system, availability, other_colors, product_code, review_count, shipping_price.

### Do I need to be logged in to beymen.com?

No. It only uses pages of beymen.com that are reachable without signing in.

### Does it change anything on beymen.com, or only read data?

It only reads. It looks things up on beymen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beymen.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beymen.com/get-product
