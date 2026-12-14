# Get SATURN product

Automatically get SATURN product on saturn.de. Get the details of one SATURN Germany product: price, delivery, seller and technical data.

- Site: saturn.de
- Address: `reduck/saturn.de/get-product`
- Updated: 2026-12-12 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check a product on saturn.de before you buy or to compare prices. You get the title, price and old price in euros, rating, images, delivery status and cost, seller, description, technical data and the other colors or sizes. For the offers of other sellers, use Get SATURN product offers. Texts are in German. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/saturn.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/saturn.de/get-product
```

## Input

- `product` (string, required): SATURN product id (the product_id of Search SATURN products, the number at the end of a product link), or the product link itself.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): SATURN product id of the page read. It differs from the id asked when SATURN sends that id to the Marketplace listing of the same product.
- `ean` (string | null, optional): EAN (GTIN-13) barcode.
- `brand` (string | null, optional)
- `price` (number | null, optional): Price of the featured offer as shown, VAT included, in the currency of currency.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5. Null when nobody rated the product.
- `seller` (string | null, optional): SATURN, or the name of the Marketplace seller of the featured offer.
- `currency` (string | null, optional): Currency of the prices, EUR. Null when price is null.
- `delivery` (string | null, optional): The home delivery line the page shows for the featured offer, in German, with its dates and its cost, for example Lieferung nach Hause 17.12.2026 - 21.12.2026 + 39,90 €. Null when the page shows none, or says that the product cannot be delivered.
- `offer_id` (string | null, optional): Id of the featured Marketplace offer. Null when SATURN sells the product.
- `variants` (array, optional): Other versions of the product (color, size), each its own product id. Empty when there are none.
- `condition` (string | null, optional): The condition the page shows under the price of the featured offer, in German, for example Refurbished: Exzellent. Null when the page shows none, as for a new offer. The offers of other sellers and their conditions come from Get SATURN product offers.
- `image_url` (string | null, optional)
- `seller_id` (string | null, optional): Marketplace seller id, null when SATURN sells it.
- `breadcrumb` (array, optional): Category path, in German. Empty when the page shows none.
- `list_price` (number | null, optional): Struck-through comparison price, null when none is shown.
- `description` (string | null, optional): Product description as plain text.
- `marketplace` (boolean | null, optional): True when a Marketplace seller sells the featured offer, not SATURN.
- `availability` (string | null, optional): The first line of the delivery block the page shows, in German, for example Lieferung nach Hause or Leider keine Lieferung möglich. The dates it shows under it are delivery_earliest and delivery_latest. Null when the page shows no delivery block.
- `review_count` (integer | null, optional)
- `shipping_cost` (number | null, optional): Shipping cost in euros.
- `shipping_price` (number | null, optional): What home delivery of the featured offer adds to price, in euros, as the page shows it. 0 when delivery is free. Null when the page shows no delivery price, or says that the product cannot be delivered.
- `specifications` (array, optional): Technical data as the site lists it, in German. It describes the product listing, not one offer: it can say refurbished ("Wiederaufbereitet: Ja") while the featured offer is new. The condition of the featured offer is condition.
- `delivery_latest` (string | null, optional): Latest delivery, ISO 8601.
- `delivery_status` (string | null, optional): Delivery status as SATURN codes it in its data, for example AVAILABLE or NOT_AVAILABLE.
- `list_price_type` (string | null, optional): What list_price is, as SATURN names it, for example RRP (manufacturer's recommended price) or LOP (lowest price of the last 30 days).
- `delivery_earliest` (string | null, optional): Earliest delivery, ISO 8601.
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get SATURN product" do?

Fetch one SATURN Germany (saturn.de, the German store) product page by product id or product link. Returns title, link, brand, barcode number, price and struck-through price of the featured offer in euros, discount, rating and review count, main image and all images, delivery status and dates, shipping cost, seller (SATURN or a Marketplace seller) with the Marketplace offer id, category path, description, technical data and the other versions of the product (colors, sizes) with their ids. The technical data describes the product listing and can say refurbished while the featured offer is new. For the offers of other sellers and the condition of each offer, use Get SATURN product offers. SATURN sends some product ids to the Marketplace listing of the same product: then product_id is the id of that listing. Texts are in German. An unknown product id fails with an error that says so.

### How do I automatically get SATURN product on saturn.de?

Ask an AI agent connected to Reduck to run reduck/saturn.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saturn.de/get-product

### Is there a saturn.de API to get SATURN product?

You do not need one. "Get SATURN product" drives the real saturn.de pages in a browser, so it works whether or not saturn.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, rating, seller, currency, delivery, offer_id, variants, condition, image_url, requested, seller_id, breadcrumb, list_price, product_id, description, marketplace, availability, review_count, shipping_cost, shipping_price, specifications, delivery_latest, delivery_status, list_price_type, delivery_earliest, discount_percentage.

### Do I need to be logged in to saturn.de?

No. It only uses pages of saturn.de that are reachable without signing in.

### Does it change anything on saturn.de, or only read data?

It only reads. It looks things up on saturn.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/saturn.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saturn.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/saturn.de/get-product
