# Get Conrad product

Automatically get Conrad product on conrad.de. Get the details of one Conrad Germany product: price, stock, delivery, technical details and the buy box offer.

- Site: conrad.de
- Address: `reduck/conrad.de/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a product on conrad.de from its order number or link. You get the brand, part number, barcode number, images, technical details and the buy box offer with seller, price, stock and delivery date. Without an account the browser sees the business store, so prices are net prices without VAT. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conrad.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conrad.de/get-product
```

## Input

- `product` (string, required): A Conrad product id (Bestell-Nr.) as Search Conrad products returns it, for example 3164696, or a conrad.de product page link.

## Output

- `url` (string, required): The product page link.
- `name` (string | null, required)
- `offer` (any, required): The offer in the buy box, or null when no seller offers the product.
- `price` (number | null, required): The price of one unit of the buy box offer, with VAT, as Conrad shows it to private customers. Null when no seller offers the product.
- `coupon` (string | null, required): Null: Conrad shows no coupon in its buy box.
- `images` (array, required): Every product picture of the page, main one first.
- `rating` (number | null, required): Null: Conrad shows no rating on its product pages.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The delivery line, in the page's words ("Lieferung Mo., 4. Jan. 2027"). Null when the page promises no date.
- `ships_to` (string | null, required): Null: Conrad names no place for its delivery line, which holds for Germany.
- `condition` (string | null, required): The condition the buy box states, for example Gut (Refurbished). Null when it states none.
- `productId` (string, required)
- `list_price` (number | null, required): The struck price before the discount. Null when the page strikes none.
- `offerCount` (integer, required): How many offers the product page lists.
- `availability` (string | null, required): The stock line of the buy box ("4497 Stück"), else its delivery line, in the page's words.
- `review_count` (integer | null, required): Null: Conrad shows no review count on its product pages. reviewCount gives the number its data holds.
- `shipping_price` (number | null, required): What standard delivery adds for one unit ordered alone. 0 when the page says delivery is free. Conrad also charges a small-order fee under a minimum order value, which its delivery terms give.
- `technicalDetails` (array, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `buyable` (boolean | null, optional)
- `category` (string | null, optional)
- `reviewCount` (integer | null, optional): The number of reviews the site's data holds, which the page does not show.
- `quantityPrices` (array, optional): The unit price from each quantity on. Empty when the price is the same for any quantity.
- `discountPercent` (number | null, optional): The discount badge beside the price, for example 20 for -20 %.
- `freeShippingWithPro` (boolean, optional): True when the page says that delivery is free with the paid Conrad PRO membership.
- `purchaseRestriction` (string | null, optional): Who cannot buy the product, in the page's words, for example that it is for companies only. Null when anyone can.
- `manufacturerPartNumber` (string | null, optional)

## FAQ

### What does "Get Conrad product" do?

Get one product of Conrad Germany (conrad.de, the German store) from its Conrad product id (Bestell-Nr.) or product page link: name, canonical link, brand, manufacturer part number, barcode number, category, pictures, technical details, price, price before the discount, prices by quantity, shipping price, stock line, delivery line, condition when it is refurbished, who cannot buy it (some products are for companies only), the offer in the buy box with its seller, and how many offers there are. Prices are those of private customers, in euros with VAT, and delivery is for Germany. The site shows no rating, coupon or delivery place, so these are null. Get Conrad product offers gives every seller's offer, at business prices without VAT. An id that is not a Conrad product fails with an error that says so.

### How do I automatically get Conrad product on conrad.de?

Ask an AI agent connected to Reduck to run reduck/conrad.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/get-product

### Is there a conrad.de API to get Conrad product?

You do not need one. "Get Conrad product" drives the real conrad.de pages in a browser, so it works whether or not conrad.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, offer, price, coupon, images, rating, buyable, category, currency, delivery, ships_to, condition, productId, list_price, offerCount, reviewCount, availability, review_count, quantityPrices, shipping_price, discountPercent, technicalDetails, freeShippingWithPro, purchaseRestriction, manufacturerPartNumber.

### Do I need to be logged in to conrad.de?

No. It only uses pages of conrad.de that are reachable without signing in.

### Does it change anything on conrad.de, or only read data?

It only reads. It looks things up on conrad.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conrad.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conrad.de/get-product
