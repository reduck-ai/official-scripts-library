# Get Joybuy France product

Automatically get Joybuy France product on joybuy.fr. Get the full details of a Joybuy France product: price, discounts, stock, specifications, seller, delivery and reviews.

- Site: joybuy.fr
- Address: `reduck/joybuy.fr/get-product`
- Updated: 2026-12-06 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy, or to follow its price. You also get its variants, related products, return policy and up to 10 reviews with a summary. Texts are in French and prices in euros. Product ids from the UK or German Joybuy stores do not work here. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/get-product
```

## Input

- `sku_id` (string, required): The product id on joybuy.fr, as Search Joybuy France products gives it (the number at the end of a /dp/ link).

## Output

- `url` (string, required): The product page's own link.
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the web product page shows first, in currency. When app_only_label is not null, the page marks this price as for the store's app only, and list_price is the struck-through price beside it. Null when the page shows none.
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
- `availability` (string | null, required): Stock state as the page declares it, for example "InStock" or "OutOfStock".
- `review_count` (integer | null, required)
- `sold` (string | null, optional): Sales count as the page shows it, for example "49k+".
- `model` (string | null, optional)
- `pickup` (string | null, optional): Pickup availability as the page shows it.
- `discount` (string | null, optional): Discount as the page shows it, for example "18 % de réduction".
- `postcode` (string | null, optional): Postcode the delivery estimate is for: the store's default one.
- `vat_note` (string | null, optional)
- `bestseller` (object | null, optional): The bestseller rank of the product, when the page shows one.
- `guarantees` (array, optional)
- `promotions` (array, optional): The promotions of the product with their price and their dates, as the page's data gives them. Empty when there are none.
- `unit_price` (string | null, optional): Price per unit as the page shows it.
- `description` (string | null, optional): The product description, as text.
- `energy_label` (object | null, optional): The EU energy label and product sheet, when the product has one.
- `return_policy` (object | null, optional)
- `app_only_label` (string | null, optional): The text the product page shows beside the price when it marks the price as for the store's app only, for example "Réservé à l'application". Null when the page shows no such text.
- `purchase_limit` (string | null, optional): Purchase limit as the page shows it, for example "Limité à 1 articles".
- `list_price_label` (string | null, optional): Name of the reference price as the page shows it, for example "Prix conseillé".
- `bought_separately_price` (number | null, optional): For a bundle, the price of its items bought one by one, in currency, as the page shows it under the price. Null for a product that is no bundle, or when the page shows none.

## FAQ

### What does "Get Joybuy France product" do?

Read one Joybuy France (joybuy.fr) product page by product id: name, brand, category path, the price the web page shows first with its reference price, discount, unit price, promotions with their end date, and whether the page marks the price as for the store's app only, availability, purchase limit, rating, sales count, bestseller rank, images, description, specifications, variants (each option with the product ids it applies to), the related products of its series, delivery options and fees, seller (Joybuy or a marketplace seller), guarantees, return policy, energy label, and the reviews the page shows: rating breakdown, AI summary, frequent topics and up to 10 reviews. The page does not always show the same price: on some loads it shows an offer as the price, with the mark "Réservé à l'application" (app_only_label) and the regular price struck through; on other loads it shows the regular price, and the offer is only in promotions, with app_only false. Texts are in French and prices in euros (EUR). Product ids belong to this store: an id from joybuy.co.uk or joybuy.de fails with an error that says the store has no such product.

### How do I automatically get Joybuy France product on joybuy.fr?

Ask an AI agent connected to Reduck to run reduck/joybuy.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/get-product

### Is there a joybuy.fr API to get Joybuy France product?

You do not need one. "Get Joybuy France product" drives the real joybuy.fr pages in a browser, so it works whether or not joybuy.fr offers an API for this.

### What information do I need to provide?

Required: sku_id.

### What does it return?

It returns url, name, sold, brand, model, price, specs, store, images, pickup, rating, seller, series, sku_id, reviews, currency, delivery, discount, postcode, variants, vat_note, bestseller, breadcrumb, guarantees, list_price, promotions, unit_price, description, availability, energy_label, review_count, return_policy, app_only_label, purchase_limit, list_price_label, bought_separately_price.

### Do I need to be logged in to joybuy.fr?

No. It only uses pages of joybuy.fr that are reachable without signing in.

### Does it change anything on joybuy.fr, or only read data?

It only reads. It looks things up on joybuy.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.fr/get-product
