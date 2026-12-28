# Get Castorama product

Automatically get Castorama product on castorama.fr. Get the full detail of one Castorama product: price, stock, delivery, specifications and images.

- Site: castorama.fr
- Address: `reduck/castorama.fr/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Give it a product link or a product id from Search Castorama products. You get the name, the price and the list price in euros, the rating, the seller, availability, delivery and pick-up options, the description and the technical specifications. Prices can change with the store or postcode chosen on the site. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/castorama.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/castorama.fr/get-product
```

## Input

- `product` (string, required): A castorama.fr product link (ends with <id>_CAFR.prd) or the product id returned by Search Castorama products, for example 5063022700711.
- `zipCode` (string, optional): A French postcode to deliver to, for example 13001, as the site's delivery postcode box takes it. Leave it out for the place the site picks for this browser; ships_to names it.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `productId` (string, required)
- `price` (number | null, optional): Current price in euros, taxes included.
- `coupon` (string | null, optional): The offer the shopper must claim or act on to pay less than the price, in the page's words with its condition: a cashback ("50€ remboursés: jusqu'à 200€ remboursés pour l'achat de 1 ou 2 outils AEG. Voir conditions en bas de la fiche produit. Offre valable du 01/11/2026 au 31/12/2026."), a free item or a basket discount. Null when the page shows none, or only a price cut already in the price.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `status` (string | null, optional)
- `offerId` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home-delivery line when home delivery is available ("Livraison sous 3 à 5 jours ouvrés - Offerte"). Null otherwise.
- `features` (array, optional)
- `ships_to` (string | null, optional): The place the page names for its delivery, in its words: the home-delivery heading ("Livraison à domicile - 13001"), else the header's postcode ("Livrer à 13001"). Null when it names none.
- `condition` (string | null, optional): Null: Castorama states no condition on its product pages.
- `listPrice` (number | null, optional): Struck-through price in euros, when the product is discounted.
- `breadcrumb` (array, optional)
- `fulfilment` (object, optional)
- `sellerType` (string | null, optional)
- `description` (string | null, optional)
- `purchasable` (boolean | null, optional)
- `reviewCount` (integer | null, optional)
- `availability` (string | null, optional): The first fulfilment line of an option the shopper can get, in the page's words ("Livré chez vous sous 4 jours ouvrés", "Disponible en Drive 2h"), else the first line. Null when the page draws none.
- `review_count` (integer | null, optional): The count beside the rating stars. Null when the page shows none.
- `shipping_price` (number | null, optional): 0 when the delivery line says Offerte, its amount when it shows one, else null (Castorama's own items show no delivery price).
- `specifications` (array, optional)

## FAQ

### What does "Get Castorama product" do?

Fetch one castorama.fr product page by its link or its product id (from Search Castorama products). Returns the name, price and struck-through list price in euros, rating and review count, the seller (Castorama or a partner seller), availability and purchasable flag, delivery and pick-up availability, description, highlights, the technical specifications, the images and the breadcrumb. Prices are those shown to this browser, which can depend on the store or postcode chosen on the site. An unknown id or a link that is not a product page fails with an error that says so.

### How do I automatically get Castorama product on castorama.fr?

Ask an AI agent connected to Reduck to run reduck/castorama.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.fr/get-product

### Is there a castorama.fr API to get Castorama product?

You do not need one. "Get Castorama product" drives the real castorama.fr pages in a browser, so it works whether or not castorama.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, price, coupon, images, rating, seller, status, offerId, currency, delivery, features, ships_to, condition, listPrice, productId, breadcrumb, fulfilment, sellerType, description, purchasable, reviewCount, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to castorama.fr?

No. It only uses pages of castorama.fr that are reachable without signing in.

### Does it change anything on castorama.fr, or only read data?

It only reads. It looks things up on castorama.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/castorama.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/castorama.fr/get-product
