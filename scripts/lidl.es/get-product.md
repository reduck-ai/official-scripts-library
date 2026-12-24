# Get Lidl Spain product

Automatically get Lidl Spain product on lidl.es. Read one product of the Lidl Spain online shop (lidl.es) from its URL or its product number: name, brand, category, price in euros, price before discount (earlier or recommended price) and discount, pictures, stock line, delivery line and home delivery charge, rating and review count with the first reviews the page shows, its options (colour, size) with the product number of each, GTINs, description and badges. Optional: the shopper's Spanish postcode, as price, delivery and stock differ between mainland Spain (the default), the Balearic Islands and the Canary Islands; ships_to gives the place the page names. A product that Lidl does not sell in that zone has no price, and says so in availability. A product number that Lidl does not know fails with cause "not_found", a postcode that does not exist with cause "invalid_place".

- Site: lidl.es
- Address: `reduck/lidl.es/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lidl.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lidl.es/get-product
```

## Input

- `id` (string, optional): Lidl's product number (the digits after /p in its URL), when the URL is not known.
- `url` (string, optional): The product's page on lidl.es, as search-products returns it.
- `zipCode` (string, optional): Spanish postcode of the shopper, for example 07001. Lidl sets the shop nearest to it, and shows the price and delivery of its zone: mainland, Balearic Islands or Canary Islands. Without it, mainland Spain.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when Lidl does not sell the product in the zone of the postcode.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, for example "Entrega hasta mié. 23.12.2026". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names: the shop set for the postcode, as street and town, for example "Carretera del Norte, Las Palmas de Gran Canaria". Null without a postcode: the page then names none and shows mainland Spain.
- `condition` (string | null, required): Null: Lidl's page states no condition for a new product.
- `availability` (string | null, required): The stock line of the page, for example "Disponible online", or its notice when Lidl does not sell the product in the zone of the postcode.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The home delivery charge of the page, 0 when it says delivery is free. Null for the Canary Islands, where the page gives a charge and a surcharge but no total: see home_delivery_charge and delivery_surcharge.
- `brand` (string | null, optional)
- `gtins` (array, optional)
- `badges` (array, optional): The ribbons and seals of the page, for example "Top valorados".
- `reviews` (array, optional): The reviews the page shows first (the six best rated).
- `category` (string | null, optional)
- `variants` (array, optional): The options the page offers (colour, size), with the product id of each value.
- `full_name` (string | null, optional)
- `list_price` (number | null, optional): The struck or reference price the page shows: the earlier price or the recommended price.
- `price_from` (boolean, optional)
- `description` (string | null, optional)
- `discount_text` (string | null, optional)
- `discount_percent` (number | null, optional)
- `delivery_surcharge` (number | null, optional): What the page adds to the standard charge for the Canary Islands. Null elsewhere.
- `home_delivery_charge` (number | null, optional): The standard home delivery charge, without the surcharge of the Canary Islands.
- `list_price_is_recommended` (boolean | null, optional)

## FAQ

### What does "Get Lidl Spain product" do?

Read one product of the Lidl Spain online shop (lidl.es) from its URL or its product number: name, brand, category, price in euros, price before discount (earlier or recommended price) and discount, pictures, stock line, delivery line and home delivery charge, rating and review count with the first reviews the page shows, its options (colour, size) with the product number of each, GTINs, description and badges. Optional: the shopper's Spanish postcode, as price, delivery and stock differ between mainland Spain (the default), the Balearic Islands and the Canary Islands; ships_to gives the place the page names. A product that Lidl does not sell in that zone has no price, and says so in availability. A product number that Lidl does not know fails with cause "not_found", a postcode that does not exist with cause "invalid_place".

### How do I automatically get Lidl Spain product on lidl.es?

Ask an AI agent connected to Reduck to run reduck/lidl.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/get-product

### Is there a lidl.es API to get Lidl Spain product?

You do not need one. "Get Lidl Spain product" drives the real lidl.es pages in a browser, so it works whether or not lidl.es offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, gtins, price, badges, images, rating, reviews, category, currency, delivery, ships_to, variants, condition, full_name, list_price, price_from, description, availability, review_count, discount_text, shipping_price, discount_percent, delivery_surcharge, home_delivery_charge, list_price_is_recommended.

### Do I need to be logged in to lidl.es?

No. It only uses pages of lidl.es that are reachable without signing in.

### Does it change anything on lidl.es, or only read data?

It only reads. It looks things up on lidl.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lidl.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lidl.es/get-product
