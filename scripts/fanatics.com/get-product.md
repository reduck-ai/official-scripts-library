# Get Fanatics product

Automatically get Fanatics product on fanatics.com. Fetch one Fanatics.com product page by its URL. Returns name, brand, price and its currency, price_max, list_price, price_text, price_note, images, availability, delivery, ships_to, shipping_price, rating, review_count, written_review_count, color, colors, sizes, badges, breadcrumb, description and details. price is the first price the page shows; price_note is the line under it, for example a coupon code that the price needs, or "Promo Exclusion". colors lists the other colors, each a product with its own URL. sizes says which sizes can be ordered. The page gives a delivery date only for a chosen size (a URL with its sku) and a US ZIP code (zipCode): ships_to is that ZIP; without them, delivery and ships_to are null. A URL that is not a product page of the store is refused.

- Site: fanatics.com
- Address: `reduck/fanatics.com/get-product`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fanatics.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fanatics.com/get-product
```

## Input

- `url` (string, required): The URL of the product page on www.fanatics.com, as Search Fanatics products returns it. A URL with the sku of a size (?sku=…, as the page writes it once a size is picked) gives the delivery line of that size.
- `zipCode` (string, optional): A US ZIP code for the delivery line, as the store's shipping location picker takes it. Without it, the store's own place, which shows no delivery date.

## Output

- `url` (string, required): The page that was read.
- `name` (string, required)
- `price` (number | null, required): The first price the page shows, in currency. price_note says when it needs a coupon code.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated the product.
- `currency` (string | null, required): ISO 4217 code of the prices. Null when the page shows no price.
- `delivery` (string | null, required): The delivery line of the page, for example "Arrives by Wed, Dec 23 to 60601". Null when the page asks for a size or a ZIP code instead.
- `ships_to` (string | null, required): The ZIP code the delivery line names. Null when the page names none.
- `condition` (string | null, required): Null: the page shows no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line of the page, else its delivery line. Null when the page shows neither.
- `review_count` (integer | null, required): The number of star ratings the page gives beside the rating.
- `requested_url` (string, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color of this product.
- `sizes` (array, optional)
- `badges` (array, optional): The badges on the picture, for example "Most Popular".
- `colors` (array, optional): Every color of the product, this one included. Each is a product page of its own.
- `details` (array, optional)
- `price_max` (number | null, optional): The upper end of the price, when the page shows a range. Null otherwise.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_note` (string | null, optional): The line under the price, as the page writes it, for example "with code: HOLIDAY" or "Promo Exclusion".
- `price_text` (string | null, optional): The price as the page writes it.
- `description` (string | null, optional)
- `written_review_count` (integer | null, optional): The number of written reviews.

## FAQ

### What does "Get Fanatics product" do?

Fetch one Fanatics.com product page by its URL. Returns name, brand, price and its currency, price_max, list_price, price_text, price_note, images, availability, delivery, ships_to, shipping_price, rating, review_count, written_review_count, color, colors, sizes, badges, breadcrumb, description and details. price is the first price the page shows; price_note is the line under it, for example a coupon code that the price needs, or "Promo Exclusion". colors lists the other colors, each a product with its own URL. sizes says which sizes can be ordered. The page gives a delivery date only for a chosen size (a URL with its sku) and a US ZIP code (zipCode): ships_to is that ZIP; without them, delivery and ships_to are null. A URL that is not a product page of the store is refused.

### How do I automatically get Fanatics product on fanatics.com?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/get-product

### Is there a fanatics.com API to get Fanatics product?

You do not need one. "Get Fanatics product" drives the real fanatics.com pages in a browser, so it works whether or not fanatics.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, sizes, badges, colors, images, rating, details, currency, delivery, ships_to, condition, price_max, breadcrumb, list_price, price_note, price_text, product_id, description, availability, review_count, requested_url, shipping_price, written_review_count.

### Do I need to be logged in to fanatics.com?

No. It only uses pages of fanatics.com that are reachable without signing in.

### Does it change anything on fanatics.com, or only read data?

It only reads. It looks things up on fanatics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fanatics.com/get-product
