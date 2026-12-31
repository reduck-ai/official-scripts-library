# Get Casas Bahia product

Automatically get Casas Bahia product on casasbahia.com.br. Read one product of Casas Bahia (casasbahia.com.br, Brazil) from its link or its item code, as Search Casas Bahia products returns them. Returns the item code, name, brand, EAN, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card price, coupon, installments, seller, every seller's offer, pictures, options (voltage, colour, size) with the link of each, rating, review count, rating breakdown, the reviews the page shows first, category path, description and specifications. coupon is the coupon the page shows, with its saving, its code and the store's rules: no price includes it, and the store often refuses it with Pix, so it then lowers the card price only. With zipCode, a Brazilian postcode (CEP), it also returns the pickup and delivery options there with their date and cost, and the price is the one of that place; without it the page shows no delivery, so delivery, shipping_price and ships_to are null. A product out of stock has a null price and the store's out-of-stock line as availability. A postcode the store does not know, or a link that is not a product, is refused.

- Site: casasbahia.com.br
- Address: `reduck/casasbahia.com.br/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casasbahia.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/get-product
```

## Input

- `url` (string, required): The product's link, for example https://www.casasbahia.com.br/.../p/55032021, or its item code, for example 55032021.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: delivery, pickup and price are then those for that place.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The coupon the page shows: its saving, the code to use at checkout and the store's rules, in the store's words. No price here includes it. When its rules exclude Pix, it lowers card_price, not a Pix price. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `offers` (array, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `card_price` (number | null, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional): The payment the price is for, for example "No Pix".
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `installments` (string | null, optional)
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `discount_percent` (number | null, optional)
- `rating_breakdown` (array, optional)
- `recommendation_percent` (number | null, optional)

## FAQ

### What does "Get Casas Bahia product" do?

Read one product of Casas Bahia (casasbahia.com.br, Brazil) from its link or its item code, as Search Casas Bahia products returns them. Returns the item code, name, brand, EAN, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card price, coupon, installments, seller, every seller's offer, pictures, options (voltage, colour, size) with the link of each, rating, review count, rating breakdown, the reviews the page shows first, category path, description and specifications. coupon is the coupon the page shows, with its saving, its code and the store's rules: no price includes it, and the store often refuses it with Pix, so it then lowers the card price only. With zipCode, a Brazilian postcode (CEP), it also returns the pickup and delivery options there with their date and cost, and the price is the one of that place; without it the page shows no delivery, so delivery, shipping_price and ships_to are null. A product out of stock has a null price and the store's out-of-stock line as availability. A postcode the store does not know, or a link that is not a product, is refused.

### How do I automatically get Casas Bahia product on casasbahia.com.br?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/get-product

### Is there a casasbahia.com.br API to get Casas Bahia product?

You do not need one. "Get Casas Bahia product" drives the real casasbahia.com.br pages in a browser, so it works whether or not casasbahia.com.br offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, offers, rating, seller, reviews, currency, delivery, in_stock, ships_to, variants, condition, breadcrumb, card_price, list_price, price_note, product_id, description, availability, installments, review_count, shipping_price, specifications, delivery_options, discount_percent, rating_breakdown, recommendation_percent.

### Do I need to be logged in to casasbahia.com.br?

No. It only uses pages of casasbahia.com.br that are reachable without signing in.

### Does it change anything on casasbahia.com.br, or only read data?

It only reads. It looks things up on casasbahia.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casasbahia.com.br/get-product
