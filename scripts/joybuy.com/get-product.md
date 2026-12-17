# Get Joybuy product

Automatically get Joybuy product on joybuy.com. Read one product page of a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr; joybuy.com sends each visitor to the store of its country) by its product link or by store and product id: name, brand, category path, the price the web page shows first with its reference price, discount, unit price, promotions with their end date, and whether the page marks the price as for the store's app only, availability, purchase limit, rating, sales count, bestseller rank, images, description, specifications, variants (each option with the product ids it applies to), the related products of its series, delivery options and fees, seller (Joybuy or a marketplace seller), guarantees, return policy, energy label, and the reviews the page shows: rating breakdown, AI summary, frequent topics and up to 10 reviews. The page does not always show the same price: on some loads it shows a promotion price with the regular price struck through; on other loads it shows the regular price, and the promotion is only in promotions. When the page marks its price as for the store's app only, price is that price, and price_app gives it too; without the mark, price_app is null. Texts are in the store's language and prices in its currency (GBP or EUR). Product ids belong to one store: an id of another store fails with an error that says the store has no such product.

- Site: joybuy.com
- Address: `reduck/joybuy.com/get-product`
- Updated: 2026-12-16 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/get-product
```

## Input

- `url` (string, optional): A product link of joybuy.co.uk, joybuy.de or joybuy.fr (a /dp/ link, as Search Joybuy products gives it). Give it, or store and sku_id.
- `store` (string, optional): The Joybuy store of sku_id. Not read when url is given.
- `sku_id` (string, optional): The product id in that store, as Search Joybuy products gives it (the number at the end of a /dp/ link).

## Output

- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the web product page shows first, in currency. It can be for the store's app only: price_app and app_only_label tell when. Null when the page shows no price.
- `specs` (array, required)
- `store` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `seller` (object | null, required)
- `series` (object | null, required)
- `sku_id` (string, required)
- `reviews` (object | null, required): Null when the product has no reviews.
- `currency` (string | null, required): ISO 4217 code of every price (GBP or EUR).
- `delivery` (array, required)
- `variants` (array, required)
- `breadcrumb` (array, required): Category path, from the top.
- `list_price` (number | null, required): Struck-through reference price, when shown.
- `availability` (string | null, required): When the product can be had, in the page's words: the delivery time of the option the page selects, or the line it shows when it cannot deliver the product to the postcode.
- `review_count` (integer | null, required)
- `welcome_price` (number | null, required): Always the same value as price_app, which is the one to read.
- `sold` (string | null, optional)
- `model` (string | null, optional)
- `pickup` (string | null, optional)
- `discount` (string | null, optional)
- `postcode` (string | null, optional): Postcode the delivery estimate is for: the store's default one.
- `vat_note` (string | null, optional)
- `condition` (string | null, optional): Null: the product page shows no condition.
- `price_app` (number | null, optional): The same price as price, when the page marks it as for the store's app only (app_only_label), such as a welcome offer for new customers. Null when the page has no such mark.
- `bestseller` (object | null, optional)
- `guarantees` (array, optional)
- `promotions` (array, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `energy_label` (object | null, optional)
- `return_policy` (object | null, optional)
- `app_only_label` (string | null, optional): The text the page shows beside the price when it marks the price as for the store's app only.
- `purchase_limit` (string | null, optional)
- `shipping_price` (number | null, optional): What home delivery to the store's default postcode adds to price, in currency, for one unit. 0 when the page says it is free. Null when the page shows no amount, for example for a product it cannot deliver now.
- `list_price_label` (string | null, optional)
- `availability_code` (string | null, optional): Stock state as the page declares it in its data, for example InStock or OutOfStock.
- `bought_separately_price` (number | null, optional): For a bundle, the price of its items bought one by one, as the page shows it.

## FAQ

### What does "Get Joybuy product" do?

Read one product page of a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr; joybuy.com sends each visitor to the store of its country) by its product link or by store and product id: name, brand, category path, the price the web page shows first with its reference price, discount, unit price, promotions with their end date, and whether the page marks the price as for the store's app only, availability, purchase limit, rating, sales count, bestseller rank, images, description, specifications, variants (each option with the product ids it applies to), the related products of its series, delivery options and fees, seller (Joybuy or a marketplace seller), guarantees, return policy, energy label, and the reviews the page shows: rating breakdown, AI summary, frequent topics and up to 10 reviews. The page does not always show the same price: on some loads it shows a promotion price with the regular price struck through; on other loads it shows the regular price, and the promotion is only in promotions. When the page marks its price as for the store's app only, price is that price, and price_app gives it too; without the mark, price_app is null. Texts are in the store's language and prices in its currency (GBP or EUR). Product ids belong to one store: an id of another store fails with an error that says the store has no such product.

### How do I automatically get Joybuy product on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/get-product

### Is there a joybuy.com API to get Joybuy product?

You do not need one. "Get Joybuy product" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Optional: url, store, sku_id.

### What does it return?

It returns url, name, sold, brand, model, price, specs, store, images, pickup, rating, seller, series, sku_id, reviews, currency, delivery, discount, postcode, variants, vat_note, condition, price_app, bestseller, breadcrumb, guarantees, list_price, promotions, unit_price, description, availability, energy_label, review_count, return_policy, welcome_price, app_only_label, purchase_limit, shipping_price, list_price_label, availability_code, bought_separately_price.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It only reads. It looks things up on joybuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/get-product
