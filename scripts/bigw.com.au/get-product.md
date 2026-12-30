# Get BIG W product

Automatically get BIG W product on bigw.com.au. Read one product of BIG W Australia (bigw.com.au) from its page URL, as List BIG W deals returns it: article number, name, brand, price in Australian dollars (the lowest one, with price_max when the page shows a range), the price before a reduction with its date, the promotion label (for example "Clearance", "20% OFF") and the saving line ("SAVE $20.00"), picture, category path, description, features, barcode, and each size or colour with its own article number, price and saving. notice is the banner the store shows on every page: while BIG W's online shop is offline after a cyber attack, it says that the products are indicative of what a local store may have and that prices may differ in-store. The page then shows no stock, delivery, place or rating, so these fields are null. The URL of a size or colour opens that one. A link the store has no page for fails with cause not_found.

- Site: bigw.com.au
- Address: `reduck/bigw.com.au/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bigw.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/get-product
```

## Input

- `url` (string, required): The product's page on bigw.com.au, for example https://www.bigw.com.au/product/apple-airpods-pro-3/p/245254. The whole address is needed: BIG W does not open a product from its number alone.

## Output

- `id` (string, required): BIG W's number for the product or for the size or colour opened.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows first: the lowest one when it shows a range.
- `coupon` (string | null, required): What the shopper must do to pay less than price (a voucher, a code), in the page's words. Null: while the online shop is offline, the pages show none.
- `images` (array, required)
- `notice` (string | null, required): The banner on top of the page, in the store's words. Null when the store shows none.
- `rating` (number | null, required): Null: the page shows no rating.
- `barcode` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `features` (array, required): The lines under the description, in page order.
- `rrp_text` (string | null, required): The recommended retail price line, for example "RRP $29.00 (50% off RRP)".
- `ships_to` (string | null, required): Null: the page names no place.
- `variants` (array, required): In page order. Empty when the product has none.
- `condition` (string | null, required): Null: the page states no condition.
- `price_max` (number | null, required): The high end when the page shows a price range. Null when it shows one price.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): BIG W's "WAS" price, which the page draws once a size is chosen when there are sizes. Null when BIG W gives none: many reductions only have a saving line.
- `description` (string | null, required)
- `promo_label` (string | null, required)
- `saving_text` (string | null, required): For example "SAVE $20.00" or "$14.50 off RRP". With several sizes or colours, each one has its own in variants.
- `availability` (string | null, required): Null: the page shows no stock line. See notice.
- `review_count` (integer | null, required): Null: the page shows no reviews.
- `original_text` (string | null, required): For example "Originally $35.00".
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `list_price_date` (string | null, required): The date beside the "WAS" price, as the page writes it (day.month.year).

## FAQ

### What does "Get BIG W product" do?

Read one product of BIG W Australia (bigw.com.au) from its page URL, as List BIG W deals returns it: article number, name, brand, price in Australian dollars (the lowest one, with price_max when the page shows a range), the price before a reduction with its date, the promotion label (for example "Clearance", "20% OFF") and the saving line ("SAVE $20.00"), picture, category path, description, features, barcode, and each size or colour with its own article number, price and saving. notice is the banner the store shows on every page: while BIG W's online shop is offline after a cyber attack, it says that the products are indicative of what a local store may have and that prices may differ in-store. The page then shows no stock, delivery, place or rating, so these fields are null. The URL of a size or colour opens that one. A link the store has no page for fails with cause not_found.

### How do I automatically get BIG W product on bigw.com.au?

Ask an AI agent connected to Reduck to run reduck/bigw.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/get-product

### Is there a bigw.com.au API to get BIG W product?

You do not need one. "Get BIG W product" drives the real bigw.com.au pages in a browser, so it works whether or not bigw.com.au offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, coupon, images, notice, rating, barcode, currency, delivery, features, rrp_text, ships_to, variants, condition, price_max, breadcrumb, list_price, description, promo_label, saving_text, availability, review_count, original_text, shipping_price, list_price_date.

### Do I need to be logged in to bigw.com.au?

No. It only uses pages of bigw.com.au that are reachable without signing in.

### Does it change anything on bigw.com.au, or only read data?

It only reads. It looks things up on bigw.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bigw.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bigw.com.au/get-product
