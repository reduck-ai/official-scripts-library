# Get MediaMarkt Switzerland product

Automatically get MediaMarkt Switzerland product on mediamarkt.ch. Fetch one MediaMarkt Switzerland (mediamarkt.ch) product page by product id or product link (the German, French or Italian link). Returns name, link, brand, barcode number, price and struck-through price in Swiss francs (CHF), discount, rating and review count, all images, the stock line, the delivery line and the shipping price the page shows, delivery dates, seller (MediaMarkt or a Marketplace seller), category path, description, technical data, the other versions of the product (colors, sizes) with their ids, and every offer the page lists (MediaMarkt's own offer and each Marketplace offer, new or refurbished, with price, condition, seller, seller rating, shipping cost and delivery dates). MediaMarkt sends some product ids to the other listing of the same product (its own listing or its Marketplace listing): then product_id is the id of the page read. Texts are in German. An unknown product id fails with an error that says so. Runs on a cloud browser in eu-central-1 without a proxy.

- Site: mediamarkt.ch
- Address: `reduck/mediamarkt.ch/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediamarkt.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/get-product
```

## Input

- `product` (string, required): MediaMarkt Switzerland product id or product link. Pass the product_id or the url of Search MediaMarkt Switzerland products, the number at the end of a product link, or the link itself (www.mediamarkt.ch, in German, French or Italian).

## Output

- `url` (string | null, required): The product page. get-product takes it.
- `name` (string | null, required)
- `price` (number | null, required): Price of the featured offer in Swiss francs as shown, VAT included.
- `images` (array, required)
- `offers` (array, required): Every offer the product page lists, in its list of offers and its panel of other offers: MediaMarkt's own offer first when MediaMarkt sells the product, then the Marketplace offers (new and refurbished) in the site's order. Empty when the product has no offer on sale.
- `rating` (number | null, required): Average rating of the product out of 5. Null when nobody rated the product.
- `seller` (string | null, required): Seller of the featured offer: MediaMarkt, or the name of the Marketplace seller.
- `currency` (string, required): The currency of price, as a code: CHF.
- `delivery` (string | null, required): The delivery line under it, in German, for example Bestellt vor 19:55, morgen geliefert or Lieferung 10.12.2026 - 14.12.2026. Null when the page shows none.
- `condition` (string | null, required): The condition the page shows under the price of the featured offer, in German, for example Refurbished: Exzellent. Null when the page shows none, as for a new offer.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): MediaMarkt product id of the page read. It differs from the id asked when MediaMarkt sends that id to the other listing of the same product (its own listing or its Marketplace listing).
- `availability` (string | null, required): The first line of the delivery block the page shows, in German, for example Online verfügbar. Null when the page shows no delivery block.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to price, in Swiss francs, as the delivery block shows it (+ CHF 0.– is 0). Null when it shows no amount.
- `ean` (string | null, optional): EAN (GTIN-13) barcode.
- `brand` (string | null, optional)
- `offer_id` (string | null, optional): Marketplace offer id of the featured offer, null when MediaMarkt sells it.
- `variants` (array, optional): Other versions of the product (color, size), each its own product id. Empty when there are none.
- `image_url` (string | null, optional)
- `seller_id` (string | null, optional): Marketplace seller id of the featured offer, null when MediaMarkt sells it.
- `breadcrumb` (array, optional): Category path, in German.
- `list_price` (number | null, optional): Struck-through comparison price in Swiss francs, null when none is shown.
- `description` (string | null, optional): Product description as plain text.
- `marketplace` (boolean | null, optional): True when a Marketplace seller sells the featured offer, not MediaMarkt.
- `seller_rating` (number | null, optional): Rating out of 5 of the Marketplace seller of the featured offer. Null when MediaMarkt sells it, or when nobody rated the seller.
- `specifications` (array, optional): Technical data as the site lists it for the product, in German. It describes the product listing, not one offer.
- `delivery_latest` (string | null, optional): Latest delivery, ISO 8601.
- `delivery_status` (string | null, optional): Delivery status as MediaMarkt codes it in its data, for example AVAILABLE or NOT_AVAILABLE.
- `list_price_type` (string | null, optional): What list_price is, as MediaMarkt names it in its data, for example XOP or RRP.
- `offer_condition` (string | null, optional): The condition of the featured offer as the site codes it in its data: NEW, or the refurbished grade. Null when MediaMarkt sells it.
- `delivery_earliest` (string | null, optional): Earliest delivery, ISO 8601.
- `discount_percentage` (number | null, optional)
- `seller_review_count` (integer | null, optional): Number of ratings of the Marketplace seller of the featured offer. Null when MediaMarkt sells it.

## FAQ

### What does "Get MediaMarkt Switzerland product" do?

Fetch one MediaMarkt Switzerland (mediamarkt.ch) product page by product id or product link (the German, French or Italian link). Returns name, link, brand, barcode number, price and struck-through price in Swiss francs (CHF), discount, rating and review count, all images, the stock line, the delivery line and the shipping price the page shows, delivery dates, seller (MediaMarkt or a Marketplace seller), category path, description, technical data, the other versions of the product (colors, sizes) with their ids, and every offer the page lists (MediaMarkt's own offer and each Marketplace offer, new or refurbished, with price, condition, seller, seller rating, shipping cost and delivery dates). MediaMarkt sends some product ids to the other listing of the same product (its own listing or its Marketplace listing): then product_id is the id of the page read. Texts are in German. An unknown product id fails with an error that says so. Runs on a cloud browser in eu-central-1 without a proxy.

### How do I automatically get MediaMarkt Switzerland product on mediamarkt.ch?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/get-product

### Is there a mediamarkt.ch API to get MediaMarkt Switzerland product?

You do not need one. "Get MediaMarkt Switzerland product" drives the real mediamarkt.ch pages in a browser, so it works whether or not mediamarkt.ch offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, offers, rating, seller, currency, delivery, offer_id, variants, condition, image_url, requested, seller_id, breadcrumb, list_price, product_id, description, marketplace, availability, review_count, seller_rating, shipping_price, specifications, delivery_latest, delivery_status, list_price_type, offer_condition, delivery_earliest, discount_percentage, seller_review_count.

### Do I need to be logged in to mediamarkt.ch?

No. It only uses pages of mediamarkt.ch that are reachable without signing in.

### Does it change anything on mediamarkt.ch, or only read data?

It only reads. It looks things up on mediamarkt.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediamarkt.ch/get-product
