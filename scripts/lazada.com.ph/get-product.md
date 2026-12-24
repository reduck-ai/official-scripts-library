# Get Lazada Philippines product

Automatically get Lazada Philippines product on lazada.com.ph. Read one product of Lazada Philippines from its URL or its item id, with an optional SKU id to read one variant. Returns its name, brand, price and price before discount in PHP with the discount label, stock text, rating with the count per star, category path, pictures, highlights, description, specification rows, the variant options and every variant with its SKU id and URL, the seller, the delivery options with their fee and time, the return policy, the promotions and vouchers, and the reviews that the product page shows first (5) with the number of review pages. A LazSelects product, which Lazada shows only in its mobile app, is refused with an error that says so.

- Site: lazada.com.ph
- Address: `reduck/lazada.com.ph/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.com.ph/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/get-product
```

## Input

- `url` (string, optional): The URL of the product page, as search-products and list_deals return it, for example https://www.lazada.com.ph/products/pdp-i4924519510.html. Give url or item_id.
- `sku_id` (string, optional): The SKU id of one variant, the number after -s in the URL. Without it, the product page shows its default variant.
- `item_id` (string, optional): The Lazada item id, the number after -i in the URL of the product. Give url or item_id.

## Output

- `url` (string, required): The page of the variant read.
- `name` (string | null, required)
- `price` (number | null, required): The price the page draws, in currency: the voucher price when the page shows a buy-it-now voucher, else the sale price.
- `images` (array, required): The pictures of the gallery of the variant.
- `sku_id` (string, required): The SKU id of the variant the page shows; price, stock, pictures, attributes, delivery and promotions are those of this variant.
- `item_id` (string, required): The item id of the page read.
- `reviews` (array, required): The reviews the product page shows first.
- `currency` (string | null, required): ISO 4217 code of the prices (PHP).
- `requested_item_id` (string, required): The item id the caller asked for.
- `brand` (string | null, optional)
- `rating` (number | null, optional): The average rating out of 5.
- `seller` (object | null, optional)
- `options` (array, optional)
- `delivery` (array, optional)
- `discount` (string | null, optional): The discount label of the page, for example -70%.
- `ships_to` (string | null, optional): The place the page names for its delivery options, in its words, for example Metro Manila~Quezon City, Quezon City, Project 6. Null when the page names none.
- `brand_url` (string | null, optional)
- `condition` (string | null, optional): The Condition row of the specifications. Null when the page shows none.
- `image_url` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `sale_price` (number | null, optional): The sale price before the voucher of coupon_text.
- `stock_text` (string | null, optional): The stock message of the page. Null when the page shows none.
- `variations` (array, optional)
- `box_content` (string | null, optional)
- `category_id` (string | null, optional)
- `coupon_text` (string | null, optional): The voucher line under the price. Null when the page shows none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page when it shows one, else the line of its first delivery option ("Guaranteed by 22-26 Dec"). Null when the page shows neither.
- `max_quantity` (integer | null, optional)
- `review_count` (integer | null, optional)
- `return_policy` (array, optional)
- `shipping_price` (number | null, optional): The fee of the first delivery option, in currency: 0 when the page says Free. Null when the page shows no delivery fee or one that is not a plain amount.
- `list_price_text` (string | null, optional)
- `rating_breakdown` (object | null, optional)
- `reviews_total_pages` (integer | null, optional)

## FAQ

### What does "Get Lazada Philippines product" do?

Read one product of Lazada Philippines from its URL or its item id, with an optional SKU id to read one variant. Returns its name, brand, price and price before discount in PHP with the discount label, stock text, rating with the count per star, category path, pictures, highlights, description, specification rows, the variant options and every variant with its SKU id and URL, the seller, the delivery options with their fee and time, the return policy, the promotions and vouchers, and the reviews that the product page shows first (5) with the number of review pages. A LazSelects product, which Lazada shows only in its mobile app, is refused with an error that says so.

### How do I automatically get Lazada Philippines product on lazada.com.ph?

Ask an AI agent connected to Reduck to run reduck/lazada.com.ph/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/get-product

### Is there a lazada.com.ph API to get Lazada Philippines product?

You do not need one. "Get Lazada Philippines product" drives the real lazada.com.ph pages in a browser, so it works whether or not lazada.com.ph offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, item_id.

### What does it return?

It returns url, name, brand, price, images, rating, seller, sku_id, item_id, options, reviews, currency, delivery, discount, ships_to, brand_url, condition, image_url, attributes, breadcrumb, highlights, list_price, price_text, promotions, sale_price, stock_text, variations, box_content, category_id, coupon_text, description, availability, max_quantity, review_count, return_policy, shipping_price, list_price_text, rating_breakdown, requested_item_id, reviews_total_pages.

### Do I need to be logged in to lazada.com.ph?

No. It only uses pages of lazada.com.ph that are reachable without signing in.

### Does it change anything on lazada.com.ph, or only read data?

It only reads. It looks things up on lazada.com.ph and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.com.ph/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.com.ph/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.com.ph/get-product
