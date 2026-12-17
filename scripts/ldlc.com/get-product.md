# Get LDLC product

Automatically get LDLC product on ldlc.com. Get the details of one LDLC product: price in euros, availability, rating and technical specifications.

- Site: ldlc.com
- Address: `reduck/ldlc.com/get-product`
- Updated: 2026-12-16 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check or compare hardware before you buy. You also get the brand, the manufacturer reference, the seller, the images, a short description and the category path. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ldlc.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ldlc.com/get-product
```

## Input

- `product` (string, required): Product id (PB00630480) or product page link (https://www.ldlc.com/fiche/PB00630480.html), from Search LDLC products.

## Output

- `mpn` (string | null, required): Manufacturer reference.
- `sku` (string | null, required): LDLC's code for the product, as the page declares it in its data. It is not the offer of a marketplace seller: see offerId.
- `url` (string, required)
- `gtin` (string | null, required): Barcode number.
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay that the page shows, in euros, taxes included. Null for a product LDLC no longer sells: see last_price.
- `specs` (array, required): The technical specifications, in page order. A specification with several values has one entry for each.
- `images` (array, required)
- `rating` (number | null, required)
- `seller` (string | null, required)
- `offerId` (string | null, required): Id of the offer the page shows, the one the cart holds: AR202403060058 for an offer of LDLC, OF000001831014 for one of a marketplace seller.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, in French: its name, then its date (Livraison à domicile ou en relais - Livré mardi 15/12), or its stock line when the page gives no date (Livraison à domicile - Rupture). Null when the page shows none.
- `condition` (string | null, required): The condition the page shows, in French, with its grade when there is one, for example Reconditionné - Excellent état or Produit d’occasion - Article jamais utilisé. Null for a new product, which shows none.
- `productId` (string, required)
- `breadcrumb` (array, required)
- `last_price` (number | null, required): The last price, in euros, that the page gives for a product LDLC no longer sells (Dernier prix). Nobody can buy at this price. Null for every other product.
- `list_price` (number | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): Whether and when the product can be had, in French as the page writes it: its stock line (En stock, 1 seul(e) en stock !, En stock dans 7/15 jours (31/12/2026), Rupture). When home delivery is sold out and a shop has it, the pickup line (Retrait en boutique - Dispo dans 1 boutique). Ce produit n'est plus en vente for a product LDLC no longer sells.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: LDLC's product page shows no delivery price.
- `price_valid_until` (string | null, required)
- `product_condition` (string | null, required): The schema.org condition the page declares in its data: NewCondition, RefurbishedCondition or UsedCondition.
- `schema_availability` (string | null, required): The schema.org availability the page declares in its data, for example InStock, BackOrder, PreOrder or OutOfStock.

## FAQ

### What does "Get LDLC product" do?

Fetch one LDLC.com product page by its product id (for example PB00630480, as Search LDLC products returns it) or its page link. Returns the name, brand, barcode number, manufacturer reference, price and struck-through list price in euros, availability, condition and home delivery line in the page's words (French), the seller, rating and review count, the images, the short description, the category breadcrumb and the technical specifications as name and value pairs. A product LDLC no longer sells has a null price and its last price in last_price. An unknown product fails with an error.

### How do I automatically get LDLC product on ldlc.com?

Ask an AI agent connected to Reduck to run reduck/ldlc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ldlc.com/get-product

### Is there a ldlc.com API to get LDLC product?

You do not need one. "Get LDLC product" drives the real ldlc.com pages in a browser, so it works whether or not ldlc.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, sku, url, gtin, name, brand, price, specs, images, rating, seller, offerId, currency, delivery, condition, productId, breadcrumb, last_price, list_price, description, availability, review_count, shipping_price, price_valid_until, product_condition, schema_availability.

### Do I need to be logged in to ldlc.com?

No. It only uses pages of ldlc.com that are reachable without signing in.

### Does it change anything on ldlc.com, or only read data?

It only reads. It looks things up on ldlc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ldlc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ldlc.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ldlc.com/get-product
