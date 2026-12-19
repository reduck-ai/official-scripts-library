# Get Alternate product

Automatically get Alternate product on alternate.de. Get an Alternate Germany product with its price in euros, availability, barcode, part number and rating.

- Site: alternate.de
- Address: `reduck/alternate.de/get-product`
- Updated: 2026-12-18 (v5)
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
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price in the currency given, VAT included.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `seller` (string | null, required)
- `category` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the availability info, for example Lieferung zwischen Mi. 23. und Do. 24. Dezember. Null when the page gives none.
- `condition` (string | null, required): For example NewCondition.
- `productId` (string, required)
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

Get one product of Alternate Germany (alternate.de, the German store) from its Alternate product id (Art.-Nr.) or product page link: name, brand, category, link, image, description, barcode number, manufacturer part number, price and currency (euros, VAT included), availability in the page's words (Sofort verfügbar), condition, seller, average rating out of 5 and review count, the shipping price beside the price (Versandkosten ab, the cheapest option), the delivery line (Lieferung zwischen Mi. 23. und Do. 24. Dezember), and whether the page offers an add to cart button. An id that is not an Alternate product fails with an error that says so. Run it with a German address (browser "cloud", country "DE"): Alternate shows a datacenter browser higher prices.

### How do I automatically get Alternate product on alternate.de?

Ask an AI agent connected to Reduck to run reduck/alternate.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/get-product

### Is there a alternate.de API to get Alternate product?

You do not need one. "Get Alternate product" drives the real alternate.de pages in a browser, so it works whether or not alternate.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, rating, seller, category, currency, delivery, condition, productId, description, ratingCount, availability, canAddToCart, review_count, shippingLabel, shipping_price, availabilityCode, manufacturerPartNumber.

### Do I need to be logged in to alternate.de?

No. It only uses pages of alternate.de that are reachable without signing in.

### Does it change anything on alternate.de, or only read data?

It only reads. It looks things up on alternate.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.de/get-product
