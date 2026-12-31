# Get Cdiscount product

Automatically get Cdiscount product on cdiscount.com. Get a Cdiscount.com product with price in euros, rating, seller, offers and variants.

- Site: cdiscount.com
- Address: `reduck/cdiscount.com/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Use the id from Search Cdiscount products. You get the brand, barcode, availability, condition, the other new and used offers, deals and the technical details. The returned id can differ when Cdiscount opens another variant. An unknown id gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdiscount.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/get-product
```

## Input

- `sku` (string, required): Cdiscount product id, as Search Cdiscount products returns it (the last part of a product URL, after f-<number>-), for example jbl1200130029967.
- `zipCode` (string, optional): A French postcode to deliver to, for example 13001, set as the page's place picker does. Without it, the page shows its default place (Paris). ships_to says which place the delivery is for.

## Output

- `sku` (string, required): Sku of the product the page shows.
- `url` (string, required)
- `name` (string | null, required)
- `deals` (array, required): Sales operations on the offer shown, for example Black Week. Empty when there are none.
- `price` (number | null, required): Price in euros of the offer shown, without the coupon.
- `coupon` (string | null, required): The code to type at checkout to pay less than price, with what it saves and its condition, in French as the page writes it, for example "-10€ dès 159€ avec MDB10". Several are separated by a semicolon. Null when the page shows none. Brand refunds after purchase are in deals.
- `images` (array, required): All product images, large size.
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `seller` (object | null, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `delivery` (string | null, required): The first delivery line the page shows for the offer shown, in French as Cdiscount writes it, for example "Livraison la plus rapide : dès après-demain - 129,99 €", "Livraison gratuite : dès lundi 14 décembre" or, for a product with one offer, "Livraison gratuite en point retrait" or "Livraison gratuite à domicile - Chez vous dès mercredi 6 janvier". Null when the page shows none, for example when the product cannot be bought.
- `ships_to` (string | null, required): The place the delivery box names, as the page writes it: by default the one Cdiscount picks (Paris, or a city near the browser), the postcode once zipCode is set. Null when the page names none.
- `variants` (array, required): Every variant of the product, this one included. Empty when the product has no variants.
- `condition` (string | null, required): Condition of a used or refurbished offer as Cdiscount writes it, for example Reconditionné - Excellent état. Null for a new product.
- `attributes` (array, required): Technical specifications, in page order.
- `breadcrumb` (array, required)
- `highlights` (array, required): Key features shown near the title.
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): Whether and when the offer shown can be had, in French as Cdiscount writes it: the stock line the page shows when the product cannot be bought ("Actuellement indisponible"), else the first delivery line of the offer, the same text as delivery. Never a button's words. Null when the page shows neither.
- `review_count` (integer | null, required)
- `requested_sku` (string, required): The sku passed in.
- `shipping_price` (number | null, required): What delivery adds to price, in euros, for the offer shown, as the page shows it: the price of the first delivery option the page shows for this offer. 0 when the page says that delivery is free. Null when the page shows no delivery price for this offer: shipping_price_message can then give the fee.
- `ean` (string | null, optional)
- `mpn` (string | null, optional): Manufacturer reference.
- `brand` (string | null, optional)
- `offer_id` (string | null, optional): Id of the seller offer the page shows first.
- `available` (boolean | null, optional): Whether the offer shown can be bought now, as Cdiscount's data says it.
- `image_url` (string | null, optional)
- `description` (string | null, optional)
- `other_offers` (object | null, optional): All offers for this product, the one shown included.
- `free_shipping` (boolean | null, optional)
- `rating_breakdown` (object | null, optional): Number of ratings per star, for example {"5_star": 54, "4_star": 12}. Stars with no rating are left out.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or OutOfStock.
- `shipping_price_message` (string | null, optional): What Cdiscount's data for the page says of delivery fees, in its words, for example "Frais de livraison à partir de 47.99€", also when the page does not draw it. Null when it says nothing.

## FAQ

### What does "Get Cdiscount product" do?

Fetch one Cdiscount.com product page by its sku (the id that Search Cdiscount products returns, for example jbl1200130029967). Returns title, brand, barcode number, manufacturer reference, price and struck-through list_price in euros, coupon (the code to type to pay less than price, with its condition), rating, review_count, rating_breakdown (number of ratings per star), availability, the delivery line and shipping_price of the offer shown (what delivery adds to price, 0 when free), shipping_price_message (Cdiscount's line on delivery fees, also when the page does not draw it), condition, the seller of the offer shown with its rating, the count and lowest price of the other new and used offers, free_shipping, deals such as Black Friday operations with their end time, breadcrumb, images, description, highlights, the technical attributes and the variants (other colors or sizes, each with its own sku, URL and price). The returned sku can differ from the requested one when Cdiscount opens another variant. An unknown sku fails with an error that says so.

### How do I automatically get Cdiscount product on cdiscount.com?

Ask an AI agent connected to Reduck to run reduck/cdiscount.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/get-product

### Is there a cdiscount.com API to get Cdiscount product?

You do not need one. "Get Cdiscount product" drives the real cdiscount.com pages in a browser, so it works whether or not cdiscount.com offers an API for this.

### What information do I need to provide?

Required: sku. Optional: zipCode.

### What does it return?

It returns ean, mpn, sku, url, name, brand, deals, price, coupon, images, rating, seller, currency, delivery, offer_id, ships_to, variants, available, condition, image_url, attributes, breadcrumb, highlights, list_price, description, availability, other_offers, review_count, free_shipping, requested_sku, shipping_price, rating_breakdown, schema_availability, shipping_price_message.

### Do I need to be logged in to cdiscount.com?

No. It only uses pages of cdiscount.com that are reachable without signing in.

### Does it change anything on cdiscount.com, or only read data?

It only reads. It looks things up on cdiscount.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdiscount.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdiscount.com/get-product
