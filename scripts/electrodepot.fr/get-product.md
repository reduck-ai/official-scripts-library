# Get Electro Dépôt product

Automatically get Electro Dépôt product on electrodepot.fr. Get one Electro Dépôt product with its price in euros, specifications and delivery or pickup availability.

- Site: electrodepot.fr
- Address: `reduck/electrodepot.fr/get-product`
- Updated: 2026-12-19 (v4)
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

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price in euros, taxes included.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5 that the page shows under the name. Null when no one rated it.
- `currency` (string, required)
- `delivery` (string | null, required): The home delivery line, in the site's words, with its price when the page shows one (for example Disponible en livraison - dès 3€90).
- `condition` (string | null, required): Condition as the site gives it, for example neuf.
- `productId` (string, required)
- `reference` (string | null, required): The product reference the site shows.
- `categories` (array, required)
- `deal_label` (string | null, required): The label above the struck-through price, as the page writes it (for example Prix en baisse).
- `description` (string | null, required)
- `formerPrice` (number | null, required): The struck-through price in euros that the page shows above the price. Null when it shows none.
- `availability` (string | null, required): The first availability line of an option the shopper can get, in the site's words (for example Disponible en drive sous 1h à Fleury-Mérogis), else the first line. The store is the one the site picks from where the browser connects.
- `review_count` (integer | null, required): The count of reviews shown beside the rating. Null when the page shows none.
- `shipping_price` (number | null, required): 0 when the delivery line says delivery is free. Null otherwise: the page gives only the price the options start from, as the price depends on the address.
- `specifications` (array, required)
- `ecoParticipation` (number | null, required): Eco-participation in euros, included in the price.
- `availability_details` (object | null, required): The store and delivery availability the site's data gives: home delivery, the delivery estimate, and pickup at the store the site chose from where the browser connects. Null when the site did not answer.

## FAQ

### What does "Get Electro Dépôt product" do?

Read one product of the Electro Dépôt French store (electrodepot.fr) from its product id or its product page link: reference, name, link, brand, price and the struck-through former price in euros (taxes included) with its label, eco-participation, condition, rating and review count, categories, images, description text, the specification table, the availability line and the home delivery line in the site's words, the delivery price when the page says delivery is free, and availability details (home delivery, delivery estimate, pickup at the store the site chose for this browser). The site picks that store from where the browser connects. A product id or link that the site does not know fails with an error that says so. Get product ids from Search Electro Dépôt products.

### How do I automatically get Electro Dépôt product on electrodepot.fr?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/get-product

### Is there a electrodepot.fr API to get Electro Dépôt product?

You do not need one. "Get Electro Dépôt product" drives the real electrodepot.fr pages in a browser, so it works whether or not electrodepot.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, currency, delivery, condition, productId, reference, categories, deal_label, description, formerPrice, availability, review_count, shipping_price, specifications, ecoParticipation, availability_details.

### Do I need to be logged in to electrodepot.fr?

No. It only uses pages of electrodepot.fr that are reachable without signing in.

### Does it change anything on electrodepot.fr, or only read data?

It only reads. It looks things up on electrodepot.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electrodepot.fr/get-product
