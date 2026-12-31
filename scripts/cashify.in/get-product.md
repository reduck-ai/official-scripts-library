# Get Cashify product

Automatically get Cashify product on cashify.in. Read one refurbished product page of Cashify (India) from its URL, as a search result gives it. Returns the variant the page selects (condition, storage, colour), with its price in rupees (null when the page says "Not Available"), the struck-through list_price, the gold_price for Cashify Gold members, the coupon (the ways the page gives to pay less: Cashify's paid GOLD membership, and the UPI/card offer, which Cashify shows to some visitors only), condition (for example "Best Value", "Fair", "Superb"), availability, in_stock and stock_left, rating and review_count, images of the page's gallery, warranty, refund days, cash on delivery, tags, the specifications of the variant, the page's options (Condition, Storage, Color) and every variant with its own price and stock, and the reviews the page holds. Pass zipCode, an Indian postal code, to get the page's delivery line for it (a date, or that Cashify does not deliver there) and ships_to; without it both are null. The page shows no delivery price. A link to a page that does not exist fails with a not_found error.

- Site: cashify.in
- Address: `reduck/cashify.in/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashify.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product
```

## Input

- `url` (string, required): The product's link, for example https://www.cashify.in/buy-refurbished-mobile-phones/renewed-apple-iphone-15 (the url of a search-products item), or its path.
- `zipCode` (string, optional): Indian postal code (PIN code) to deliver to, 6 digits, for example "400001". Without it Cashify gives no delivery date.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): How to pay less than price, in the page's words, for example "Get it for ₹44,099 with GOLD; Pay full amount today ₹43,218, Includes ₹881 UPI/card offer". GOLD is Cashify's paid membership; the second amount counts both GOLD and the offer. Cashify shows the UPI/card offer to some visitors only. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The line of the page's delivery check for zipCode, for example "Delivery by Mon, 28 Dec'26 by 10:00 PM" or "Delivery is not available to this pincode". Null without zipCode.
- `ships_to` (string | null, required): The postal code in the page's delivery check. Null without zipCode: the page then names no place.
- `condition` (string | null, required)
- `availability` (string | null, required): "Out of Stock" when the page says so, else its delivery line for zipCode.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `tags` (array, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `storage` (string | null, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `warranty` (string | null, optional)
- `assured_by` (string | null, optional)
- `gold_price` (number | null, optional)
- `list_price` (number | null, optional)
- `stock_left` (integer | null, optional)
- `variant_id` (integer | null, optional)
- `refund_days` (integer | null, optional)
- `product_type` (string | null, optional)
- `variant_name` (string | null, optional)
- `cod_available` (boolean, optional)
- `emi_available` (boolean, optional)
- `specifications` (object, optional)

## FAQ

### What does "Get Cashify product" do?

Read one refurbished product page of Cashify (India) from its URL, as a search result gives it. Returns the variant the page selects (condition, storage, colour), with its price in rupees (null when the page says "Not Available"), the struck-through list_price, the gold_price for Cashify Gold members, the coupon (the ways the page gives to pay less: Cashify's paid GOLD membership, and the UPI/card offer, which Cashify shows to some visitors only), condition (for example "Best Value", "Fair", "Superb"), availability, in_stock and stock_left, rating and review_count, images of the page's gallery, warranty, refund days, cash on delivery, tags, the specifications of the variant, the page's options (Condition, Storage, Color) and every variant with its own price and stock, and the reviews the page holds. Pass zipCode, an Indian postal code, to get the page's delivery line for it (a date, or that Cashify does not deliver there) and ships_to; without it both are null. The page shows no delivery price. A link to a page that does not exist fails with a not_found error.

### How do I automatically get Cashify product on cashify.in?

Ask an AI agent connected to Reduck to run reduck/cashify.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product

### Is there a cashify.in API to get Cashify product?

You do not need one. "Get Cashify product" drives the real cashify.in pages in a browser, so it works whether or not cashify.in offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, sku, url, name, tags, brand, color, price, coupon, images, rating, options, reviews, storage, currency, delivery, in_stock, ships_to, variants, warranty, condition, assured_by, gold_price, list_price, stock_left, variant_id, refund_days, availability, product_type, review_count, variant_name, cod_available, emi_available, shipping_price, specifications.

### Do I need to be logged in to cashify.in?

No. It only uses pages of cashify.in that are reachable without signing in.

### Does it change anything on cashify.in, or only read data?

It only reads. It looks things up on cashify.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashify.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashify.in/get-product
