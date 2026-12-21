# Get Cashify product

Automatically get Cashify product on cashify.in. Read one refurbished product page of Cashify (India) from its URL, as a search result gives it. Returns the variant the page selects (condition, storage, colour), with its price in rupees, the struck-through list_price, the gold_price for Cashify Gold members, condition (for example "Best Value", "Fair", "Superb"), availability ("Out of Stock" when the page says so), in_stock and stock_left, rating and review_count, images of the page's gallery, warranty, refund days, cash on delivery, tags, the specifications of the variant, the page's options (Condition, Storage, Color) and every variant with its own price and stock, and the reviews the page holds. Delivery needs a postal code on Cashify, so delivery and shipping_price are null. A link to a page that does not exist fails with a not_found error.

- Site: cashify.in
- Address: `reduck/cashify.in/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashify.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product
```

## Input

- `url` (string, required): The product's link, for example https://www.cashify.in/buy-refurbished-mobile-phones/renewed-apple-iphone-15 (the url of a search-products item), or its path.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: Cashify shows delivery only for a postal code.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Cashify shows delivery only for a postal code.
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

Read one refurbished product page of Cashify (India) from its URL, as a search result gives it. Returns the variant the page selects (condition, storage, colour), with its price in rupees, the struck-through list_price, the gold_price for Cashify Gold members, condition (for example "Best Value", "Fair", "Superb"), availability ("Out of Stock" when the page says so), in_stock and stock_left, rating and review_count, images of the page's gallery, warranty, refund days, cash on delivery, tags, the specifications of the variant, the page's options (Condition, Storage, Color) and every variant with its own price and stock, and the reviews the page holds. Delivery needs a postal code on Cashify, so delivery and shipping_price are null. A link to a page that does not exist fails with a not_found error.

### How do I automatically get Cashify product on cashify.in?

Ask an AI agent connected to Reduck to run reduck/cashify.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product

### Is there a cashify.in API to get Cashify product?

You do not need one. "Get Cashify product" drives the real cashify.in pages in a browser, so it works whether or not cashify.in offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, tags, brand, color, price, images, rating, options, reviews, storage, currency, delivery, in_stock, variants, warranty, condition, assured_by, gold_price, list_price, stock_left, variant_id, refund_days, availability, product_type, review_count, variant_name, cod_available, emi_available, shipping_price, specifications.

### Do I need to be logged in to cashify.in?

No. It only uses pages of cashify.in that are reachable without signing in.

### Does it change anything on cashify.in, or only read data?

It only reads. It looks things up on cashify.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashify.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashify.in/get-product
