# Get congstar product

Automatically get congstar product on congstar.de. Read one device of congstar.de from its URL or its id: name, brand, price, discount, stock line, shipping price, pictures, colours and memory sizes with their own prices, the ways to pay, the price with each tariff, technical data and what is in the box. Every device is sold with a mobile tariff: price is the total for the device alone with the tariff named in price_condition, and monthly_price is the monthly payment for the device and the tariff together. The variant and the tariff are those of the URL (or of variant_id and tariff_id); without them, the cheapest variant and the tariff the shop preselects. return_deal is the option to give the device back at the end for lower monthly payments. The shop shows no product ratings or reviews. A device that is no longer sold is refused with an error that says so.

- Site: congstar.de
- Address: `reduck/congstar.de/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/congstar.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/congstar.de/get-product
```

## Input

- `id` (string, optional): The device id from Search congstar products. Give url or id.
- `url` (string, optional): The page of the device, for example https://www.congstar.de/geraete/apple/apple-iphone-17/. Its planId and deviceVariantId are used when present. Give url or id.
- `tariff_id` (integer, optional): The tariff the price is for, by its id from tariffs. Omit for the one in the URL, else the one the shop preselects.
- `variant_id` (string, optional): The colour and memory size to read, by its id from variants. Omit for the one in the URL, else the cheapest.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Total price of the device alone when bought with the tariff named in price_condition (Gesamtpreis). The tariff is paid on top.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no product ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line beside the total, for example "zzgl. 4,99 € Versandkosten". Null when shipping costs nothing.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): "neu" (new) or "neuwertig" (refurbished), in the shop's words.
- `list_price` (number | null, required): Null: the shop strikes no price through. price_before_discount gives the price without the tariff's discount.
- `variant_id` (string, required): The variant that was read.
- `availability` (string | null, required): The stock line of the variant, for example "Lieferbar in 1-2 Wochen".
- `review_count` (integer | null, required): Null: the shop shows no product reviews.
- `shipping_price` (number | null, required): What shipping adds to price.
- `deal` (string | null, optional): The discount badge, for example "486 € Rabatt durch Allnet Flat M". Already taken off price.
- `gtin` (string | null, optional)
- `brand` (string, optional)
- `tariff` (any, optional): The tariff that the price depends on.
- `tariffs` (array, optional): Each tariff the device is sold with, and the total price of the device with it.
- `category` (string, optional)
- `variants` (array, optional): Each colour and memory size that is sold, with its own price for the same tariff.
- `attributes` (object, optional): The technical data of the page.
- `highlights` (array, optional)
- `in_the_box` (array, optional)
- `properties` (array, optional)
- `return_deal` (object | null, optional): The congstar Rückgabedeal: lower monthly payments, and at the end the shopper gives the device back or pays a last amount to keep it. Null when the device has none.
- `down_payment` (number | null, optional): One-time payment for the device at the order, part of price.
- `installments` (integer | null, optional): Months the device is paid over.
- `variant_name` (string, optional): The shop's name of the variant, with its memory size and colour.
- `energy_rating` (string | null, optional)
- `monthly_price` (number | null, optional): Monthly payment for the device and the tariff together.
- `selling_points` (array, optional)
- `payment_options` (array, optional): The ways to pay the device with the tariff, without the return deal.
- `price_condition` (string, optional): The tariff the price depends on, for example "im Paket mit Allnet Flat M".
- `product_sheet_url` (string | null, optional)
- `device_monthly_price` (number | null, optional)
- `price_before_discount` (number | null, optional): Total price of the same device without the discount that deal names: its price with a tariff that can be cancelled monthly. Null when there is no discount.

## FAQ

### What does "Get congstar product" do?

Read one device of congstar.de from its URL or its id: name, brand, price, discount, stock line, shipping price, pictures, colours and memory sizes with their own prices, the ways to pay, the price with each tariff, technical data and what is in the box. Every device is sold with a mobile tariff: price is the total for the device alone with the tariff named in price_condition, and monthly_price is the monthly payment for the device and the tariff together. The variant and the tariff are those of the URL (or of variant_id and tariff_id); without them, the cheapest variant and the tariff the shop preselects. return_deal is the option to give the device back at the end for lower monthly payments. The shop shows no product ratings or reviews. A device that is no longer sold is refused with an error that says so.

### How do I automatically get congstar product on congstar.de?

Ask an AI agent connected to Reduck to run reduck/congstar.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/get-product

### Is there a congstar.de API to get congstar product?

You do not need one. "Get congstar product" drives the real congstar.de pages in a browser, so it works whether or not congstar.de offers an API for this.

### What information do I need to provide?

Optional: id, url, tariff_id, variant_id.

### What does it return?

It returns id, url, deal, gtin, name, brand, price, coupon, images, rating, tariff, tariffs, category, currency, delivery, ships_to, variants, condition, attributes, highlights, in_the_box, list_price, properties, variant_id, return_deal, availability, down_payment, installments, review_count, variant_name, energy_rating, monthly_price, selling_points, shipping_price, payment_options, price_condition, product_sheet_url, device_monthly_price, price_before_discount.

### Do I need to be logged in to congstar.de?

No. It only uses pages of congstar.de that are reachable without signing in.

### Does it change anything on congstar.de, or only read data?

It only reads. It looks things up on congstar.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/congstar.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/congstar.de/get-product
