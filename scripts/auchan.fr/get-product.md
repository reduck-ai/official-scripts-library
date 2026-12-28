# Get an Auchan product

Automatically get an Auchan product on auchan.fr. Get an Auchan France product with price in euros, price per kilo, availability and rating.

- Site: auchan.fr
- Address: `reduck/auchan.fr/get-product`
- Updated: 2026-12-27 (v6)
- Author: Reduck AI (reduck)

## About

Give it the product's id, reference or link. Grocery prices show only for a chosen store, so pass a postcode and it picks the nearest store as a guest. Without a postcode, grocery prices can be empty. It also gives the number of marketplace offers. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auchan.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auchan.fr/get-product
```

## Input

- `product` (string, required): The product id or reference from Search Auchan products (for example "C1178046"), or an auchan.fr product link.
- `zipCode` (string, optional): French postcode (5 digits). The script chooses the nearest drive or Click & Collect store Auchan lists for it, and the price is that store's.
- `postcode` (string, optional): The old name of zipCode: the same postcode.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros of the offer shown, null when the site shows none (no store chosen).
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: a multi-buy ("-68% sur le 2ème") or a credit on the Auchan Waaoh loyalty account ("10 % cagnottés"), with the page's end date of the offer ("Promotion valable jusqu'au 11/01/2027"); several joined by " ; ". Null when the page shows none. A direct discount (struck price) is already in price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery option of the page, in French as it writes it: its name, estimated date and price ("Livraison à domicile - Estimée le 23/12/2026 - 7,00€"). Null when the product cannot be delivered home.
- `ships_to` (string | null, required): The place the site names for the shopper, as its header writes it ("Retrait: Auchan Click&Collect Supermarché Tolbiac-Paris"). Null when no store is chosen: the site then names no place.
- `condition` (string | null, required): Null: Auchan states no condition beside the offer (a refurbished product says it in its name).
- `productId` (string, required)
- `reference` (string | null, required)
- `availability` (string | null, required): Availability as the page states it (a schema.org value).
- `review_count` (integer | null, required): Number of reviews shown beside the rating. Null when the page shows none.
- `shipping_price` (number | null, required): Price in euros of home delivery as the page's delivery section lists it; 0 when it says free. Null when the product cannot be delivered home (pickup only).
- `brand` (string | null, optional)
- `stock` (integer | null, optional)
- `store` (object | null, optional): The store this run chose from the postcode, or null when no postcode was given.
- `seller` (string | null, optional): Marketplace seller of the offer shown; null for an offer of the Auchan store.
- `offerId` (string | null, optional)
- `sellerId` (string | null, optional)
- `packaging` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price of the offer shown, in euros. Null when the page shows none.
- `offerCount` (integer, optional): Number of sellers that offer the product (1 when only one offer is shown).
- `sellerType` (string | null, optional)
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional): The same as review_count.
- `canAddToCart` (boolean, optional)
- `pricePerUnit` (string | null, optional)
- `deliveryChannel` (string | null, optional)

## FAQ

### What does "Get an Auchan product" do?

Read one product of the Auchan France store (auchan.fr) from its product id, its reference or its link: name, brand, description, packaging, price in euros, price per kilo or per litre, availability, rating and review count, images, the breadcrumb of categories, and the offer the page shows first (offer id, seller id and type, delivery channel, stock), with the number of offers when marketplace sellers also sell it (Get Auchan product offers lists them). Auchan shows grocery prices only for a chosen store: pass a postcode and the script chooses the nearest drive or Click & Collect store the site lists for it, as a guest. Without a postcode, and when this browser has chosen no store before, grocery prices are null. An id or link that the store does not have fails with a message that says so.

### How do I automatically get an Auchan product on auchan.fr?

Ask an AI agent connected to Reduck to run reduck/auchan.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.fr/get-product

### Is there a auchan.fr API to get an Auchan product?

You do not need one. "Get an Auchan product" drives the real auchan.fr pages in a browser, so it works whether or not auchan.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode, postcode.

### What does it return?

It returns url, name, brand, price, stock, store, coupon, images, rating, seller, offerId, currency, delivery, sellerId, ships_to, condition, packaging, productId, reference, breadcrumb, list_price, offerCount, sellerType, description, reviewCount, availability, canAddToCart, pricePerUnit, review_count, shipping_price, deliveryChannel.

### Do I need to be logged in to auchan.fr?

No. It only uses pages of auchan.fr that are reachable without signing in.

### Does it change anything on auchan.fr, or only read data?

It only reads. It looks things up on auchan.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auchan.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auchan.fr/get-product
