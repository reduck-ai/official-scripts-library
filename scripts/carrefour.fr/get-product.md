# Get Carrefour product

Automatically get Carrefour product on carrefour.fr. Get the full details of one Carrefour.fr product, with its price in euros, availability and the best other offer.

- Site: carrefour.fr
- Address: `reduck/carrefour.fr/get-product`
- Updated: 2026-12-18 (v8)
- Author: Reduck AI (reduck)

## About

Give it a barcode number or a product link. You get the title, brand, price and unit price, seller, availability, purchase limit, category, images, description and rating. An unknown barcode number makes the run fail with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/get-product
```

## Input

- `product` (string, required): Barcode number of the product (8 to 14 digits), or a carrefour.fr/p/... link.
- `postal_code` (string, optional): A French postal code, for example "75011". When you give it, pickup_stores lists the Carrefour stores near it and whether each one has the product in stock, as the page's store availability search shows them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price in euros of the offer of fulfillment. With a struck-through promotion, the price after the promotion.
- `images` (array, required)
- `rating` (number | null, required): The product's average rating out of 5, not the seller's. Null when nobody rated it.
- `seller` (string, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `delivery` (string | null, required): The delivery line of the offer, as the buy box writes it: "Disponible en livraison" for Carrefour's home delivery, or a partner seller's line with its cost and delay ("Livraison 59.99€ sous 2 à 7 jours ouvrés"). Null for a store pickup or grocery offer, and when postal_code made the product another offer than the one the page selects.
- `available` (boolean, required): Whether the offer can be bought in its fulfillment mode, and only in that mode. Without postal_code, a store_pickup offer is the virtual store's (store.is_virtual): true does not mean that a real store has it. With postal_code, store_pickup is kept only when a store of pickup_stores has the product in stock; otherwise the offer is the next available option of the buy box (Livraison, then Vendeurs partenaires), or store_pickup with false when there is none.
- `condition` (string | null, required): Always null: the page shows no condition.
- `fulfillment` (string | null, required): How the buyer gets the offer: store_pickup (pickup in a store), home_delivery (Carrefour delivers), marketplace_delivery (a partner seller delivers), or drive_or_delivery (a grocery item of the store, for its Drive or its delivery). Without postal_code, the option the buy box selects first for a visitor with no store. Null when the product has no offer.
- `availability` (string | null, required): What the buy box of the product page says about getting the offer it selects for a visitor with no store, copied: the line under the option buttons ("Dès aujourd'hui selon votre magasin", "Disponible en livraison"), else a partner seller's delivery line ("Livraison 59.99€ sous 2 à 7 jours ouvrés"). Null when the page shows neither, as on a grocery page, and when postal_code made the product another offer than that one.
- `review_count` (integer | null, required): The number of ratings beside the product's stars. Null when nobody rated it.
- `shipping_price` (number | null, required): What delivery adds to price, in euros, as a partner seller's delivery line gives it; 0 when the line says that it is free ("Livraison offerte"). Null when delivery is null, and for Carrefour's home delivery, whose fee depends on the cart: delivery_terms gives its fees.
- `purchase_options` (array, required): The option buttons of the buy box ("Options d'achat et de livraison") as a visitor with no store sees them, in page order, whatever postal_code is. A non-food page has "Retrait magasin" and "Livraison", and "Vendeurs partenaires" when partner sellers sell it. A grocery page has one "Drive ou Livraison" block. Empty when the page shows only partner sellers.
- `fulfillment_label` (string | null, required): The page's label for fulfillment: "Retrait magasin", "Livraison", "Vendeurs partenaires" or "Drive ou Livraison".
- `brand` (string | null, optional)
- `store` (any, optional): The store of the offer, for store_pickup and drive_or_delivery. Null for a delivery offer. A visitor who chose no store gets the virtual store (is_virtual): its offer is not the stock of a real store, and pickup_stores gives the real ones.
- `category` (array, optional)
- `offer_id` (string | null, optional): The offer of fulfillment. Without postal_code it is the offer the buy box shows first, which Add Carrefour product to cart adds when you give no offer id.
- `list_price` (number | null, optional): The struck-through price ("au lieu de") next to price, in euros. Null when the page shows none.
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional)
- `other_offers` (integer, optional)
- `pickup_stores` (array | null, optional): Only with postal_code: the stores near it, nearest first, as the page's store availability search lists them. An empty list when no store near it has the product (the page says "Ce produit n'est pas disponible à proximité"). Null without postal_code.
- `delivery_terms` (string | null, optional): Carrefour's home delivery terms for this product as plain text (delays, fees, pickup points), as the page shows them behind "En savoir plus". The page gives no delivery price or date for one offer of Carrefour: the fee depends on the cart. Null when home delivery is not available.
- `promotion_labels` (array, optional): The promotion badges of the offer, as the page writes them, for example "1 acheté = 70€ de remise" or "Vu en catalogue".
- `unit_price_label` (string | null, optional)
- `best_other_offer_price` (number | null, optional)

## FAQ

### What does "Get Carrefour product" do?

Read one Carrefour.fr product from its barcode number (as Search Carrefour products returns it) or its product link, as the product page shows it to a visitor who chose no store: name, brand, link, price in euros with the struck-through price and promotion badges, unit price, seller, availability and how the buyer gets the offer (fulfillment: store pickup, home delivery, partner seller, or grocery Drive or delivery) and from which store, the buttons of the buy box (Retrait magasin, Livraison, Vendeurs partenaires) each with its availability text, Carrefour's home delivery terms, purchase limit, category path, images, description, rating, and the other offers. A visitor with no store gets Carrefour's virtual store: its pickup offer is not the stock of a real store. Give a postal_code to list the stores near it with their stock; then the product offers pickup only when one of them has it in stock, else the next option of the buy box. An unknown barcode number fails with an error that says so.

### How do I automatically get Carrefour product on carrefour.fr?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/get-product

### Is there a carrefour.fr API to get Carrefour product?

You do not need one. "Get Carrefour product" drives the real carrefour.fr pages in a browser, so it works whether or not carrefour.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: postal_code.

### What does it return?

It returns id, url, name, brand, price, store, images, rating, seller, category, currency, delivery, offer_id, available, condition, list_price, description, fulfillment, availability, max_quantity, other_offers, review_count, pickup_stores, delivery_terms, shipping_price, promotion_labels, purchase_options, unit_price_label, fulfillment_label, best_other_offer_price.

### Do I need to be logged in to carrefour.fr?

No. It only uses pages of carrefour.fr that are reachable without signing in.

### Does it change anything on carrefour.fr, or only read data?

It only reads. It looks things up on carrefour.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.fr/get-product
