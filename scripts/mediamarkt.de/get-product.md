# Get MediaMarkt product

Automatically get MediaMarkt product on mediamarkt.de. Get one MediaMarkt Germany product in full: price, discount, rating, delivery, technical data and every offer.

- Site: mediamarkt.de
- Address: `reduck/mediamarkt.de/get-product`
- Updated: 2026-12-12 (v9)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. You get the new and refurbished offers of the product, each with its price and seller, and its other colors and sizes. Use it to follow a price or compare offers. Texts are in German and prices in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediamarkt.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/get-product
```

## Input

- `product` (string, required): MediaMarkt product id or product link. The argument is named product: pass the product_id of Search MediaMarkt products here, or the number at the end of a product link, or the link itself.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): Price of the featured offer in euros as shown, VAT included.
- `offers` (array, required): Every offer the product page lists, in its list of offers and its panel of other offers: MediaMarkt's own offer first when MediaMarkt sells the product, then the Marketplace offers (new and refurbished) in the site's order. Empty when the product has no offer on sale.
- `rating` (number | null, required): Average rating of the product out of 5. Null when nobody rated the product.
- `seller` (string | null, required): Seller of the featured offer: MediaMarkt, or the name of the Marketplace seller.
- `currency` (string, required): The currency of price, as a code: EUR.
- `delivery` (string | null, required): The home delivery line the page shows for the featured offer, in German, with its dates and its cost, for example Lieferung nach Hause 15.12.2026 - 16.12.2026 + 0,– €. Null when the page shows none, or says that the product cannot be delivered.
- `condition` (string | null, required): The condition the page shows under the price of the featured offer, in German, for example Refurbished: Exzellent. Null when the page shows none, as for a new offer.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): MediaMarkt product id of the page read. It differs from the id asked when MediaMarkt sends that id to the Marketplace listing of the same product.
- `availability` (string | null, required): The first line of the delivery block the page shows, in German, for example Lieferung nach Hause or Leider keine Lieferung möglich. The dates it shows under it are delivery_earliest and delivery_latest. Null when the page shows no delivery block.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery of the featured offer adds to price, in euros, as the page shows it. 0 when the page says versandkostenfrei. Null when the page shows no delivery price.
- `ean` (string | null, optional): EAN (GTIN-13) barcode.
- `brand` (string | null, optional)
- `images` (array, optional)
- `offer_id` (string | null, optional): Marketplace offer id of the featured offer, null when MediaMarkt sells it.
- `variants` (array, optional): Other versions of the product (color, size), each its own product id. Empty when there are none.
- `image_url` (string | null, optional)
- `seller_id` (string | null, optional): Marketplace seller id of the featured offer, null when MediaMarkt sells it.
- `breadcrumb` (array, optional): Category path, in German.
- `list_price` (number | null, optional): Struck-through comparison price in euros, null when none is shown.
- `description` (string | null, optional): Product description as plain text.
- `marketplace` (boolean | null, optional): True when a Marketplace seller sells the featured offer, not MediaMarkt.
- `seller_rating` (number | null, optional): Rating out of 5 of the Marketplace seller of the featured offer. Null when MediaMarkt sells it, or when nobody rated the seller.
- `shipping_cost` (number | null, optional): Shipping cost of the featured offer in euros.
- `specifications` (array, optional): Technical data as the site lists it for the product, in German. It describes the product listing, not one offer: it can say refurbished ("Wiederaufbereitet: Ja") while an offer is new. The condition of each offer is in offers.
- `delivery_latest` (string | null, optional): Latest delivery, ISO 8601.
- `delivery_status` (string | null, optional): Delivery status as MediaMarkt codes it in its data, for example AVAILABLE, PARTIALLY_AVAILABLE or NOT_AVAILABLE.
- `list_price_type` (string | null, optional): What list_price is, as MediaMarkt names it: RRP (manufacturer's recommended price) or LOP (lowest price of the last 30 days).
- `offer_condition` (string | null, optional): The condition of the featured offer as the site codes it in its data: NEW, or the refurbished grade (EXCELLENT, VERY_GOOD, GOOD). Null when MediaMarkt sells it, for which the site's data gives no condition.
- `delivery_earliest` (string | null, optional): Earliest delivery, ISO 8601.
- `discount_percentage` (number | null, optional)
- `seller_review_count` (integer | null, optional): Number of ratings of the Marketplace seller of the featured offer. Null when MediaMarkt sells it.

## FAQ

### What does "Get MediaMarkt product" do?

Fetch one MediaMarkt Germany (mediamarkt.de) product page by product id or product link. The argument is named product: pass the product_id of Search MediaMarkt products as product. Returns title, link, brand, barcode number, price and struck-through price in euros, discount, rating and review count, main image and all images, delivery status and dates, shipping cost, category path, description, technical data and the other versions of the product (colors, sizes) with their ids. It also returns the featured offer (seller, and for a Marketplace seller its offer id, rating, review count and the condition the site states), and every offer the page lists in its list of offers and its panel of other offers: MediaMarkt's own offer and each Marketplace offer, new or refurbished, with price, condition, seller, seller rating, shipping cost and delivery dates. The condition of an offer comes from that offer. The technical data describes the product listing and can say refurbished while an offer is new. MediaMarkt sends some product ids to the Marketplace listing of the same product: then product_id is the id of that listing. Texts are in German. An unknown product id fails with an error that says so.

### How do I automatically get MediaMarkt product on mediamarkt.de?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/get-product

### Is there a mediamarkt.de API to get MediaMarkt product?

You do not need one. "Get MediaMarkt product" drives the real mediamarkt.de pages in a browser, so it works whether or not mediamarkt.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, offers, rating, seller, currency, delivery, offer_id, variants, condition, image_url, requested, seller_id, breadcrumb, list_price, product_id, description, marketplace, availability, review_count, seller_rating, shipping_cost, shipping_price, specifications, delivery_latest, delivery_status, list_price_type, offer_condition, delivery_earliest, discount_percentage, seller_review_count.

### Do I need to be logged in to mediamarkt.de?

No. It only uses pages of mediamarkt.de that are reachable without signing in.

### Does it change anything on mediamarkt.de, or only read data?

It only reads. It looks things up on mediamarkt.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediamarkt.de/get-product
