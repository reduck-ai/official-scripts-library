# Get Alternate product

Automatically get Alternate product on alternate.de. Get an Alternate Germany product with its price in euros, availability, barcode, part number and rating.

- Site: alternate.de
- Address: `reduck/alternate.de/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to check one product on alternate.de from its article number or link. You also get the name, brand, category, description, seller, condition and whether the page offers an add to cart button. Prices include VAT. An id that is not an Alternate product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alternate.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alternate.de/get-product
```

## Input

- `product` (string, required): An Alternate product id (Art.-Nr.) as Search Alternate products returns it, for example 1864243, or an alternate.de product page link.

## Output

- `ean` (string | null, required)
- `url` (string | null, required)
- `name` (string | null, required): The name as the page's title writes it, with the brand.
- `brand` (string | null, required)
- `price` (number | null, required): Price in the currency given, VAT included, without the coupon.
- `badges` (array, required): The badges above the title (Gratis Versand, Sparbundle, + Beigabe, € 75,00 Cashback).
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words: a cashback to claim from the maker after the purchase (€ 75,00 Cashback, then its dates and steps), or a voucher code. Several are separated by a vertical bar. Null when the page shows none.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Average rating out of 5.
- `seller` (string | null, required)
- `category` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the availability info, for example Lieferung zwischen Mi. 23. und Do. 24. Dezember. Null when the page gives none.
- `ships_to` (string | null, required): Null: the page names no place for its delivery line, which is one promise for Germany.
- `condition` (string | null, required): The condition the page shows, for example Refurbished Zustand exzellent, or B-Ware. Null when it shows none: a new product.
- `productId` (string, required)
- `list_price` (number | null, required): The struck-through price before the discount. Null when the page shows none.
- `promotions` (array, required): The promotions the page shows for the product, in its words: those of its promotions menu, then its banners.
- `bundleOffer` (object | null, required): The offer Gemeinsam günstiger: other products that cost less when bought with this one, with the total for all. The price of this product alone does not change. Null when the page shows none.
- `description` (string | null, required)
- `ratingCount` (number | null, required): The same as review_count.
- `availability` (string | null, required): Availability as the page writes it, in German, for example Sofort verfügbar.
- `canAddToCart` (boolean, required): True when the product page shows an add to cart button.
- `review_count` (number | null, required): The count of ratings shown beside the stars ("bei 101 Bewertungen").
- `shippingLabel` (string | null, required): The words of the page beside the price about VAT and delivery.
- `shipping_price` (number | null, required): The delivery cost the page shows beside the price ("zzgl. Versandkosten ab € 7,99": the cheapest option), in euros. 0 when the page says delivery is free.
- `availabilityCode` (string | null, required): Availability as the site gives it to search engines, for example InStock.
- `manufacturerPartNumber` (string | null, required)

## FAQ

### What does "Get Alternate product" do?

Get one product of Alternate Germany (alternate.de, the German store) from its Alternate product id (Art.-Nr.) or product page link: name with its brand, category, link, every picture of the gallery, description, barcode number, manufacturer part number, price, the struck-through price before a discount and currency (euros, VAT included), the coupon that lowers the price (a cashback to claim after the purchase, with its dates and steps, or a voucher code), the badges and promotions the page shows, its bundle offer (another product cheaper when bought with this one), availability in the page's words (Sofort verfügbar, Artikel kann derzeit nicht gekauft werden), condition when the page shows one (Refurbished Zustand exzellent, B-Ware; null for a new product), seller, average rating out of 5 and review count, the shipping price beside the price (Versandkosten ab, the cheapest option), the delivery line (Lieferung zwischen Mi. 23. und Do. 24. Dezember), and whether the page offers an add to cart button. Delivery is one promise for Germany: the site names no place (ships_to is null) and takes no postcode or country. An id that is not an Alternate product fails with an error that says so.

### How do I automatically get Alternate product on alternate.de?

Ask an AI agent connected to Reduck to run reduck/alternate.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/get-product

### Is there a alternate.de API to get Alternate product?

You do not need one. "Get Alternate product" drives the real alternate.de pages in a browser, so it works whether or not alternate.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, badges, coupon, images, rating, seller, category, currency, delivery, ships_to, condition, productId, list_price, promotions, bundleOffer, description, ratingCount, availability, canAddToCart, review_count, shippingLabel, shipping_price, availabilityCode, manufacturerPartNumber.

### Do I need to be logged in to alternate.de?

No. It only uses pages of alternate.de that are reachable without signing in.

### Does it change anything on alternate.de, or only read data?

It only reads. It looks things up on alternate.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.de/get-product
