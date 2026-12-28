# Get AliExpress product

Automatically get AliExpress product on aliexpress.com. Get the details of one AliExpress product: price, rating, seller and every variant with its stock.

- Site: aliexpress.com
- Address: `reduck/aliexpress.com/get-product`
- Updated: 2026-12-27 (v21)
- Author: Reduck AI (reduck)

## About

Give it a product id or link, for example from the Search AliExpress products script. You get the title, images, category, sold count, the seller's store and feedback rate, and each variant with its options, price and stock. The variant id is what the add to cart script takes. Prices and texts follow the browser's AliExpress site and currency. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aliexpress.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product
```

## Input

- `product` (string, required): AliExpress product id (the id of Search AliExpress products, e.g. 1005006609803679) or the link of a product page (https://www.aliexpress.com/item/<id>.html, any country site).
- `sku_id` (string, optional): The variant to open, by the sku_id of one of the product's variants (from a run without it). The price, availability, shipping and delivery are then those of this variant. A sold-out variant comes back with available false and its stock line ("Ausverkauft"), and no shipping or delivery, as the page shows none for it. Omit it to get the variant the page selects.
- `country` (string, optional): AliExpress's "Ship to" choice: the two-letter code of the shopper's country, e.g. "FR". The product is then read for that country: its store, language, currency, price, shipping and delivery. Without it, AliExpress picks the country of the browser's IP address.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price of the selected variant: the one the page selects (often its cheapest, which can be another option than the one you want), or sku_id. variants gives the price of each one. The coupon is not taken off it.
- `coupon` (string | null, required): What the page says the shopper must do to pay less than price, in its words: use a coupon ("$3.00 off over $80.00"), buy several ("$11.69 each, ≥ 10 pieces") or pay with AliExpress coins ("Extra 5% off with coins"). Several are separated by "; ". An offer of a payment service (Klarna) is in payment_offer. Null when the page shows none.
- `currency` (string | null, required)
- `ships_to` (string | null, required): The Ship to country the page's delivery is for, as AliExpress's Ship to picker names it, e.g. "United States" or "France": every field is as the page shows it for that country. Null when the page names none.
- `variants` (array, required)
- `available` (boolean, required): True when the product has stock and can be bought. False when the page says it cannot deliver it to the browser's address (it then shows no buy button). With sku_id: when that variant can be bought.
- `productId` (string, required): The product id AliExpress opened. It can differ from the requested one: the US-site ids (3256...) open the same product under its global id (1005...).
- `badges` (array, optional): The badges the page shows on the product, in the order of the page: first the image before the title, such as the brand badge "Marke+" of a Brand+ listing, then any ranking badge under the rating. The page draws most of them as an image only: then text is null. An empty list when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (object, optional)
- `sku_id` (string | null, optional): The selected variant; Add AliExpress product to cart adds it when no sku_id is given.
- `coupons` (array, optional): The store and platform coupons the page shows under the price, each in its words, e.g. "15,00€ Rabatt auf 139,00€". They are in coupon too, and not taken off price.
- `returns` (string | null, optional): The returns line, e.g. "Rückgabe bis 90 Tage kostenlos". Null when the page shows none.
- `delivery` (string | null, optional): The delivery date line of that option, in the page's words, e.g. "Zustellung: Um Dez 18 - 26". Null when the page shows none, as when it cannot deliver to the browser's address.
- `discount` (string | null, optional): The percent off beside the price, in the page's words, e.g. "50% off". Null when the page shows none.
- `tax_note` (string | null, optional): The line under the price about VAT and import duties, e.g. "Preis inkl. MwSt. | Zölle werden an der Kasse berechnet". Null when the page shows none.
- `condition` (string | null, optional): Null: AliExpress product pages show no condition.
- `sold_text` (string | null, optional)
- `price_text` (string | null, optional)
- `ships_from` (string | null, optional): The ship-from line the page shows beside the shipping line, in its words, e.g. "Versand von Germany". Null when the page shows none.
- `category_id` (string | null, optional)
- `availability` (string | null, optional): The stock line of the selected variant ("Nur 2 übrig", "999 verfügbar", "Ausverkauft"), else the delivery line.
- `review_count` (integer | null, optional)
- `payment_offer` (string | null, optional): The payment offer line under the price, e.g. "Genießen Sie bis zu 33 € Rabatt beim Checkout mit Klarna".
- `shipping_text` (string | null, optional): The shipping line of the selected delivery option, in the page's words, e.g. "Standard: Kostenloser Versand", "Standard: 5,47€" or "Kostenloser Versand · Versand von Germany". When the page cannot deliver the product to the browser's address, its words for that: "Dieses Produkt kann nicht an Ihre Adresse versendet werden. Wählen Sie ein anderes Produkt oder eine andere Adresse aus."
- `original_price` (number | null, optional): The struck-through price beside the price, in currency. Null when the page shows none, as is usual in the EU.
- `shipping_price` (number | null, optional): What delivery of the selected variant adds to price, in currency: 0 when the page says shipping is free. Null when the page shows no amount in that currency, or no delivery (a sold-out sku_id, or an address the page cannot deliver to).

## FAQ

### What does "Get AliExpress product" do?

Fetch one AliExpress product from its id or its product page link (as returned by Search AliExpress products), optionally on one variant (sku_id). Returns the title; the price and currency of the selected variant (the one the page selects, often its cheapest, or the sku_id asked; variants gives each variant's price), with the struck-through original price and the percent off when the page shows them; coupon, what the page says to do to pay less (use a coupon, buy several, pay with coins), never taken off the price; its shipping cost and shipping line, its delivery line and where it ships from (ships_from, as the page writes it), the returns line, the tax line under the price and payment offers in the page's words; availability, rating, review count, sold-count text, images, category, badges; the seller (store name, store id, seller id, positive feedback rate, followers, country); and every variant with its sku id, options, price, stock line and whether it can be bought. When delivery is free only above a minimum basket, shipping_text says so and shipping_price is null. When the page says the product cannot be shipped to the browser's address, shipping_text holds that line, shipping_price and delivery are null and available is false: a search card's "local shipping" banner does not prove delivery. A sold-out variant asked by sku_id comes back with available false, and no shipping or delivery. Prices and texts follow the AliExpress site and currency of the browser, or of the country passed. An unknown product, a sku_id the product does not have, a product AliExpress does not sell in the browser's region, or a link that is not a product page fails with an error that says so.

### How do I automatically get AliExpress product on aliexpress.com?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product

### Is there a aliexpress.com API to get AliExpress product?

You do not need one. "Get AliExpress product" drives the real aliexpress.com pages in a browser, so it works whether or not aliexpress.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: sku_id, country.

### What does it return?

It returns url, name, price, badges, coupon, images, rating, seller, sku_id, coupons, returns, currency, delivery, discount, ships_to, tax_note, variants, available, condition, productId, sold_text, price_text, ships_from, category_id, availability, review_count, payment_offer, shipping_text, original_price, shipping_price.

### Do I need to be logged in to aliexpress.com?

No. It only uses pages of aliexpress.com that are reachable without signing in.

### Does it change anything on aliexpress.com, or only read data?

It only reads. It looks things up on aliexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aliexpress.com/get-product
