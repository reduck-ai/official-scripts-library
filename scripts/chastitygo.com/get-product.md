# Get ChastityGo product

Automatically get ChastityGo product on chastitygo.com. Read one product of ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories) from its link or its id, as Search ChastityGo products and List ChastityGo deals return them. Returns the name, SKU, price in US dollars, price before a discount, pictures, stock line, rating, review count and the reviews the page shows, options with their values, every variation with its own price and stock, highlights, description and category path. When the price depends on an option, price is the first one the page shows (the lowest) and price_max the highest; variation says which variation price, delivery and tax are for. Pass variation_id to read another one. The page gives no delivery price: the shop's cart gives it for one unit, with the tax added at checkout, for the place set by country and zipCode, or the place the shop assumes; ships_to names it. For a made-to-measure product, whose required fields are in custom_fields, the cart gives no quote: delivery is then null and delivery_notice says why. store_coupons lists the shop's discount codes with their conditions; they are not taken off price. A product that does not exist fails with cause "not_found", a place the shop refuses with cause "invalid_place".

- Site: chastitygo.com
- Address: `reduck/chastitygo.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chastitygo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/get-product
```

## Input

- `product` (string, required): The product's link on chastitygo.com, the last part of that link (for example ht-v4-chastity-cage-sq15543), or its id (for example 497).
- `country` (string, optional): The country code to deliver to, for example NL. Default: US when zipCode is given.
- `zipCode` (string, optional): The postcode to deliver to, for example 10001: a US one, or one of country.
- `variation_id` (string, optional): The variation to read, as variations[].id gives it. Default: the one the page's first price is for.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price the page shows (the lowest one of a range), or the price of variation_id.
- `coupon` (string | null, required): Null: the product page shows none. See store_coupons for the codes of the whole shop.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `options` (array, required)
- `reviews` (array, required): The reviews the product page shows first, 5 at most.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery option the cart selects, in its words, for example "Basic Freight: $4.00" or "Free Shipping".
- `ships_to` (string | null, required): The place of the delivery and the tax, as the shop's cart holds it, for example "10001, US".
- `condition` (string | null, required): Null: the page shows none.
- `list_price` (number | null, required): The struck-through price beside price. Null when the page strikes none.
- `variations` (array, required)
- `availability` (string | null, required): The stock line of the page ("Out of stock"), else the delivery line. Null when there is neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery of one unit adds to price, as the shop's cart gives it. 0 when it is free. Null when the cart gives none.
- `sku` (string | null, optional)
- `tax` (number | null, optional): The tax the cart adds to price for that place. 0 when it adds none.
- `badges` (array, optional)
- `in_stock` (boolean, optional): Whether the product, or the variation read, can be bought.
- `price_max` (number | null, optional): The end of the price range. Null when the page shows one price.
- `tax_label` (string | null, optional)
- `variation` (object | null, optional): The variation that price, delivery and tax are for. Null when the product has none.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_text` (string | null, optional): The price line of the page, for example "$46.99 – $49.99".
- `description` (string | null, optional)
- `review_pages` (integer, optional): The number of pages of reviews; the product page shows one of them.
- `custom_fields` (array, optional): What a made-to-measure product asks the shopper to fill in.
- `store_coupons` (array | null, optional): The discount codes of the shop's Coupon Info page, to type at checkout. They depend on the order's amount and are not taken off price. Null when that page did not answer.
- `delivery_notice` (string | null, optional): Why the cart gives no delivery, in its words, for example "Field Waist Size(cm) is required".
- `delivery_options` (array, optional)
- `variations_complete` (boolean, optional): False when the product has over 30 variations: the page then lists none, and variations holds only the one read. A link with other options (?attribute_pa_color=pink) reads another.

## FAQ

### What does "Get ChastityGo product" do?

Read one product of ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories) from its link or its id, as Search ChastityGo products and List ChastityGo deals return them. Returns the name, SKU, price in US dollars, price before a discount, pictures, stock line, rating, review count and the reviews the page shows, options with their values, every variation with its own price and stock, highlights, description and category path. When the price depends on an option, price is the first one the page shows (the lowest) and price_max the highest; variation says which variation price, delivery and tax are for. Pass variation_id to read another one. The page gives no delivery price: the shop's cart gives it for one unit, with the tax added at checkout, for the place set by country and zipCode, or the place the shop assumes; ships_to names it. For a made-to-measure product, whose required fields are in custom_fields, the cart gives no quote: delivery is then null and delivery_notice says why. store_coupons lists the shop's discount codes with their conditions; they are not taken off price. A product that does not exist fails with cause "not_found", a place the shop refuses with cause "invalid_place".

### How do I automatically get ChastityGo product on chastitygo.com?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/get-product

### Is there a chastitygo.com API to get ChastityGo product?

You do not need one. "Get ChastityGo product" drives the real chastitygo.com pages in a browser, so it works whether or not chastitygo.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode, variation_id.

### What does it return?

It returns id, sku, tax, url, name, price, badges, coupon, images, rating, options, reviews, currency, delivery, in_stock, ships_to, condition, price_max, tax_label, variation, attributes, breadcrumb, highlights, list_price, price_text, variations, description, availability, review_count, review_pages, custom_fields, store_coupons, shipping_price, delivery_notice, delivery_options, variations_complete.

### Do I need to be logged in to chastitygo.com?

No. It only uses pages of chastitygo.com that are reachable without signing in.

### Does it change anything on chastitygo.com, or only read data?

It only reads. It looks things up on chastitygo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chastitygo.com/get-product
