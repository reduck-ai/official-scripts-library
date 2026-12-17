# Get Joybuy Germany product

Automatically get Joybuy Germany product on joybuy.de. Get one Joybuy Germany product in full: price, discount, rating, delivery, seller and recent reviews.

- Site: joybuy.de
- Address: `reduck/joybuy.de/get-product`
- Updated: 2026-12-16 (v10)
- Author: Reduck AI (reduck)

## About

Give it the product id. You also get its variants, specifications and the review summary the page shows. Use it to follow a price or check a product before you buy. Texts are in German and prices in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.de/get-product
```

## Input

- `sku_id` (string, required): The product id on joybuy.de, as Search Joybuy Germany products gives it (the number at the end of a /dp/ link).

## Output

- `url` (string, required): The product page's own link.
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the web product page shows first, in currency. It can be for the store's app only: price_app and app_only_label tell when. Null when the page shows no price.
- `specs` (array, required): The specifications table.
- `store` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `seller` (object | null, required)
- `series` (object | null, required): The related products the page offers to switch to (for example the storage sizes of a phone, or the other models of a line), each with its product ids.
- `sku_id` (string, required)
- `reviews` (object | null, required): Null when the product has no reviews.
- `currency` (string | null, required): ISO 4217 code of every price: EUR.
- `delivery` (array, required): Delivery options as the page shows them.
- `variants` (array, required): Variant dimensions (for example color, purchase method) with their options. Empty when the product has none.
- `breadcrumb` (array, required): Category path, from the top.
- `list_price` (number | null, required): Struck-through reference price, in currency, when shown.
- `availability` (string | null, required): When the product can be had, in the page's words: the delivery time of the option the page selects, or the line it shows when it cannot deliver the product to the postcode.
- `review_count` (integer | null, required)
- `welcome_price` (number | null, required): Always the same value as price_app, which is the one to read.
- `sold` (string | null, optional): Sales count as the page shows it, for example "49k+".
- `model` (string | null, optional)
- `pickup` (string | null, optional): Pickup availability as the page shows it.
- `discount` (string | null, optional): Discount as the page shows it, for example "29% Rabatt".
- `postcode` (string | null, optional): Postcode the delivery estimate is for: the store's default one.
- `vat_note` (string | null, optional)
- `condition` (string | null, optional): Null: the product page shows no condition.
- `price_app` (number | null, optional): The same price as price, when the page marks it as for the store's app only (app_only_label), such as the offer for new customers (Willkommensangebot). Null when the page has no such mark.
- `bestseller` (object | null, optional): The bestseller rank of the product, when the page shows one.
- `guarantees` (array, optional)
- `promotions` (array, optional): The promotions of the product with their price and their dates, as the page's data gives them. Empty when there are none.
- `unit_price` (string | null, optional): Price per unit as the page shows it.
- `description` (string | null, optional): The product description, as text.
- `energy_label` (object | null, optional): The EU energy label and product sheet, when the product has one.
- `return_policy` (object | null, optional)
- `app_only_label` (string | null, optional): The text the product page shows beside the price when it marks the price as for the store's app only, for example "Nur in der App". Null when the page shows no such text.
- `purchase_limit` (string | null, optional): Purchase limit as the page shows it, for example "Max. 1 Stück".
- `shipping_price` (number | null, optional): What home delivery to the store's default postcode adds to price, in currency, for one unit. 0 when the page says it is free. Null when the page shows no amount, for example for a product it cannot deliver now.
- `list_price_label` (string | null, optional): Name of the reference price as the page shows it, for example "UVP".
- `availability_code` (string | null, optional): Stock state as the page declares it in its data, for example "InStock" or "OutOfStock".
- `bought_separately_price` (number | null, optional): For a bundle, the price of its items bought one by one, in currency, as the page shows it under the price. Null for a product that is no bundle, or when the page shows none.

## FAQ

### What does "Get Joybuy Germany product" do?

Read one Joybuy Germany (joybuy.de) product page by product id: name, brand, category path, the price the web page shows first with its reference price, discount, unit price, promotions with their end date, and whether the page marks the price as for the store's app only, availability, purchase limit, rating, sales count, bestseller rank, images, description, specifications, variants (each option with the product ids it applies to), the related products of its series, delivery options and fees, seller (Joybuy or a marketplace seller), guarantees, return policy, energy label, and the reviews the page shows: rating breakdown, AI summary, frequent topics and up to 10 reviews. Some pages show an offer (for example the Willkommensangebot) with the mark "Nur in der App" (app_only_label) and the UVP struck through: price is then the price of that offer, and price_app gives it too; without the mark, price_app is null. The page does not always show the same price: on some loads it shows a promotion price with the regular price struck through; on other loads it shows the regular price, and the cheaper promotion is only in promotions, with app_only false. Texts are in German and prices in euros (EUR). Product ids belong to this store: an id from joybuy.co.uk or joybuy.fr fails with an error that says the store has no such product.

### How do I automatically get Joybuy Germany product on joybuy.de?

Ask an AI agent connected to Reduck to run reduck/joybuy.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.de/get-product

### Is there a joybuy.de API to get Joybuy Germany product?

You do not need one. "Get Joybuy Germany product" drives the real joybuy.de pages in a browser, so it works whether or not joybuy.de offers an API for this.

### What information do I need to provide?

Required: sku_id.

### What does it return?

It returns url, name, sold, brand, model, price, specs, store, images, pickup, rating, seller, series, sku_id, reviews, currency, delivery, discount, postcode, variants, vat_note, condition, price_app, bestseller, breadcrumb, guarantees, list_price, promotions, unit_price, description, availability, energy_label, review_count, return_policy, welcome_price, app_only_label, purchase_limit, shipping_price, list_price_label, availability_code, bought_separately_price.

### Do I need to be logged in to joybuy.de?

No. It only uses pages of joybuy.de that are reachable without signing in.

### Does it change anything on joybuy.de, or only read data?

It only reads. It looks things up on joybuy.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.de/get-product
