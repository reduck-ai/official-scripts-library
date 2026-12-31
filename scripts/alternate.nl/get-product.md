# Get Alternate Netherlands product

Automatically get Alternate Netherlands product on alternate.nl. Get one product of Alternate Netherlands (alternate.nl) from its Alternate product id or product page link: name, brand, variant line, category, link, pictures, description, barcode number, manufacturer part number, price and currency (euros, VAT included), price before a discount when the page shows one, coupon (the cashback the shopper can claim, such as € 50,00 Cashback, never taken off the price), badges, running promotions with their conditions (such as a gift card for a later order), stock line, shipping line and its price, dispatch line, condition, seller, average rating out of 5 and review count, and whether the page offers an add to cart button. Delivery is for the Netherlands: the site has no choice of place. Texts are in Dutch, as the site writes them. An id that is not an Alternate product fails with an error that says so.

- Site: alternate.nl
- Address: `reduck/alternate.nl/get-product`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alternate.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alternate.nl/get-product
```

## Input

- `product` (string, required): An Alternate product id as Search Alternate Netherlands products returns it, for example 100206307, or an alternate.nl product page link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros, VAT included, before the coupon.
- `coupon` (string | null, required): What the shopper can claim to pay less than price, in the site's words, such as € 50,00 Cashback: money the brand pays back after the purchase. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line beside the price, such as Gratis standaard verzending.
- `ships_to` (string | null, required): The place the site names for delivery. Null: Alternate names none, its delivery is one promise for the Netherlands.
- `condition` (string | null, required): Null for a new product.
- `productId` (string, required)
- `availability` (string | null, required): The stock line, such as Op voorraad.
- `review_count` (number | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `variant` (string | null, optional): The line under the name (part number, interface, form).
- `category` (string | null, optional)
- `dispatch` (string | null, optional): The line under the stock, such as voor 22:00 uur besteld, vandaag verzonden.
- `priceText` (string | null, optional)
- `list_price` (number | null, optional): The struck price the page shows above the price.
- `promotions` (string | null, optional): The running promotions button, such as 1 Lopende actie.
- `description` (string | null, optional)
- `canAddToCart` (boolean, optional)
- `listPriceHint` (string | null, optional): What the site says the struck price is, such as Beste prijs van de afgelopen 30 dagen.
- `promotionDetails` (array, optional): The promotions that the running promotions button opens. Empty when the page has no such button.
- `manufacturerPartNumber` (string | null, optional)

## FAQ

### What does "Get Alternate Netherlands product" do?

Get one product of Alternate Netherlands (alternate.nl) from its Alternate product id or product page link: name, brand, variant line, category, link, pictures, description, barcode number, manufacturer part number, price and currency (euros, VAT included), price before a discount when the page shows one, coupon (the cashback the shopper can claim, such as € 50,00 Cashback, never taken off the price), badges, running promotions with their conditions (such as a gift card for a later order), stock line, shipping line and its price, dispatch line, condition, seller, average rating out of 5 and review count, and whether the page offers an add to cart button. Delivery is for the Netherlands: the site has no choice of place. Texts are in Dutch, as the site writes them. An id that is not an Alternate product fails with an error that says so.

### How do I automatically get Alternate Netherlands product on alternate.nl?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/get-product

### Is there a alternate.nl API to get Alternate Netherlands product?

You do not need one. "Get Alternate Netherlands product" drives the real alternate.nl pages in a browser, so it works whether or not alternate.nl offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, badges, coupon, images, rating, seller, variant, category, currency, delivery, dispatch, ships_to, condition, priceText, productId, list_price, promotions, description, availability, canAddToCart, review_count, listPriceHint, shipping_price, promotionDetails, manufacturerPartNumber.

### Do I need to be logged in to alternate.nl?

No. It only uses pages of alternate.nl that are reachable without signing in.

### Does it change anything on alternate.nl, or only read data?

It only reads. It looks things up on alternate.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.nl/get-product
