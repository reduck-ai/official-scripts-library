# Get Electro Dépôt product

Automatically get Electro Dépôt product on electrodepot.fr. Get one Electro Dépôt product with its price in euros, specifications and delivery or pickup availability.

- Site: electrodepot.fr
- Address: `reduck/electrodepot.fr/get-product`
- Updated: 2026-12-23 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy it from the French store. Give a product id or link, for example from the Search Electro Dépôt products script. You get the description, the specification table, the delivery fee and the eco-participation. Store pickup details are often empty, because the site picks a store only for some browsers. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electrodepot.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/get-product
```

## Input

- `product` (string, required): Product id from Search Electro Dépôt products (for example 36453), or a product page link such as https://www.electrodepot.fr/casque-bluetooth-edenwood-supra-b01.html.
- `zipCode` (string, optional): A French postcode, for example 69001: the delivery options and their price are then those the page lists for that place.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price in euros, taxes included.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5 that the page shows under the name. Null when no one rated it.
- `currency` (string, required)
- `delivery` (string | null, required): Without zipCode, the home delivery line, in the site's words, with its price when the page shows one (for example Disponible en livraison - dès 3€90). With zipCode, the first option the delivery panel lists for that place, in its words (for example Livraison en point relais - COLISSIMO - Retrait à partir du 28 décembre 2026 - 2€90).
- `ships_to` (string | null, required): The place the delivery panel names after zipCode is set (for example Lyon (69001), Rhône, France). Null without zipCode: the page's delivery line names no place.
- `condition` (string | null, required): Condition as the site gives it, for example neuf.
- `productId` (string, required)
- `reference` (string | null, required): The product reference the site shows.
- `categories` (array, required)
- `deal_label` (string | null, required): The label above the struck-through price, as the page writes it (for example Prix en baisse).
- `description` (string | null, required)
- `formerPrice` (number | null, required): The struck-through price in euros that the page shows above the price. Null when it shows none.
- `availability` (string | null, required): The first availability line of an option the shopper can get, in the site's words (for example Disponible en drive sous 1h à Fleury-Mérogis), else the first line. The store is the one the site picks from where the browser connects.
- `review_count` (integer | null, required): The count of reviews shown beside the rating. Null when the page shows none.
- `shipping_price` (number | null, required): With zipCode, the price of the first option the delivery panel lists for that place. Without it, 0 when the delivery line says delivery is free, else null: the line gives only the price the options start from.
- `specifications` (array, required)
- `ecoParticipation` (number | null, required): Eco-participation in euros, included in the price.
- `availability_details` (object | null, required): The store and delivery availability the site's data gives: home delivery, the delivery estimate, and pickup at the store the site chose from where the browser connects. Null when the site did not answer.

## FAQ

### What does "Get Electro Dépôt product" do?

Read one product of the Electro Dépôt French store (electrodepot.fr) from its product id or its product page link: reference, name, link, brand, price and the struck-through former price in euros (taxes included) with its label, eco-participation, condition, rating and review count, categories, images, description text, the specification table, the availability line and the home delivery line in the site's words, and availability details (home delivery, delivery estimate, pickup at the store the site chose for this browser). The site picks that store from where the browser connects. Give a French postcode (zipCode) to get the delivery options the page lists for that place: delivery and shipping_price are then the first option it lists, and ships_to names the place; without it, ships_to is null and the delivery price is known only when delivery is free. A postcode the site knows no place for fails with an error that says so, as does a product id or link that the site does not know. Get product ids from Search Electro Dépôt products.

### How do I automatically get Electro Dépôt product on electrodepot.fr?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/get-product

### Is there a electrodepot.fr API to get Electro Dépôt product?

You do not need one. "Get Electro Dépôt product" drives the real electrodepot.fr pages in a browser, so it works whether or not electrodepot.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, price, images, rating, currency, delivery, ships_to, condition, productId, reference, categories, deal_label, description, formerPrice, availability, review_count, shipping_price, specifications, ecoParticipation, availability_details.

### Do I need to be logged in to electrodepot.fr?

No. It only uses pages of electrodepot.fr that are reachable without signing in.

### Does it change anything on electrodepot.fr, or only read data?

It only reads. It looks things up on electrodepot.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electrodepot.fr/get-product
