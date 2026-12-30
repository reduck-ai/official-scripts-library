# Get BAUHAUS Germany product

Automatically get BAUHAUS Germany product on bauhaus.info. Fetch one product of bauhaus.info, the German DIY and garden store, from its link or its product number (as Search BAUHAUS Germany products returns them). Returns name, brand, EAN, seller (BAUHAUS or a marketplace seller), pictures, price and struck-through price in euros with the word before it (Statt or UVP), the unit, the quantity discount with its prices, stock online, the cost, time and method of home delivery (shipping_price is 0 when free), stock and pickup time in one BAUHAUS store, rating, its breakdown per star, the ten newest reviews, the variants with their links, breadcrumb, highlights, description, technical attributes, documents and return policy. The store, which ships_to names, is the closest to zipCode (a German postcode), else the one the shop picks for the visitor. A product that does not exist fails with an error that says so. Texts are in German.

- Site: bauhaus.info
- Address: `reduck/bauhaus.info/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.info/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/get-product
```

## Input

- `id` (string, optional): The product number ("Prod.-Nr."), for example 20724487, Set-Z01261165 for a set or MP-000014564 for a marketplace product. It is used when both are given.
- `url` (string, optional): The link of the product page, for example https://www.bauhaus.info/tischbohrmaschinen/bosch-tischbohrmaschine-pbd-40/p/20724487. Give url or id.
- `zipCode` (string, optional): A German postcode: the BAUHAUS store closest to it is chosen, and its stock and pickup time are given.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, VAT included, for the unit of price_unit.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the shop's quantity discount, with the price from each quantity on. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery lines: time, cost or the amount from which it is free ("Versandkostenfrei ab 30€"), and method. Null when the product is not sold online.
- `ships_to` (string | null, required): The BAUHAUS store the page names, for example "BAUHAUS Frankfurt". Null when none is chosen.
- `condition` (string | null, required): Null: the page states none.
- `list_price` (number | null, required): The struck-through price. list_price_label says what it is. Null when the page shows none.
- `availability` (string | null, required): The stock line of the first option the shopper can get: online, else the store of ships_to. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery adds to the price. 0 when free. Null when the product is not sold online, or when the cost depends on the basket: delivery then says from which amount it is free.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `seller` (string | null, optional): Who sells it: BAUHAUS, or a seller of its marketplace. Null when it is not sold online.
- `options` (array, optional): The variants the page offers, each a product of its own.
- `reviews` (array | null, optional): The ten newest reviews, as the page lists them first. Null when they could not be read.
- `savings` (string | null, optional): For example "Ersparnis: 10,08 €".
- `subtitle` (string | null, optional)
- `documents` (array, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_text` (string | null, optional)
- `price_unit` (string | null, optional): What the price is for, for example "pro Stück inkl. MwSt." or "Karton (2,494 m²)".
- `unit_price` (string | null, optional): For example "(1 m² = 8,45 €)".
- `description` (string | null, optional)
- `energy_class` (string | null, optional)
- `return_policy` (string | null, optional)
- `price_validity` (string | null, optional): The dates of a promotional price, as the page writes them.
- `shipping_method` (string | null, optional)
- `list_price_label` (string | null, optional): The word before the struck-through price: "Statt" (the shop's price before) or "UVP" (the maker's recommended price). Null when there is none.
- `rating_breakdown` (object | null, optional): The number of ratings per star.
- `scope_of_delivery` (string | null, optional)
- `availability_store` (string | null, optional): The store of ships_to and its stock line. Null for a product no store sells.
- `availability_online` (string | null, optional)
- `availability_other_store` (string | null, optional): The other store the page proposes when the store of ships_to has none, for example "Verfügbar in Hanau (17 Sets)". Null when it proposes none.

## FAQ

### What does "Get BAUHAUS Germany product" do?

Fetch one product of bauhaus.info, the German DIY and garden store, from its link or its product number (as Search BAUHAUS Germany products returns them). Returns name, brand, EAN, seller (BAUHAUS or a marketplace seller), pictures, price and struck-through price in euros with the word before it (Statt or UVP), the unit, the quantity discount with its prices, stock online, the cost, time and method of home delivery (shipping_price is 0 when free), stock and pickup time in one BAUHAUS store, rating, its breakdown per star, the ten newest reviews, the variants with their links, breadcrumb, highlights, description, technical attributes, documents and return policy. The store, which ships_to names, is the closest to zipCode (a German postcode), else the one the shop picks for the visitor. A product that does not exist fails with an error that says so. Texts are in German.

### How do I automatically get BAUHAUS Germany product on bauhaus.info?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/get-product

### Is there a bauhaus.info API to get BAUHAUS Germany product?

You do not need one. "Get BAUHAUS Germany product" drives the real bauhaus.info pages in a browser, so it works whether or not bauhaus.info offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, pickup, rating, seller, options, reviews, savings, currency, delivery, ships_to, subtitle, condition, documents, attributes, breadcrumb, highlights, list_price, price_text, price_unit, unit_price, description, availability, energy_class, review_count, return_policy, price_validity, shipping_price, shipping_method, list_price_label, rating_breakdown, scope_of_delivery, availability_store, availability_online, availability_other_store.

### Do I need to be logged in to bauhaus.info?

No. It only uses pages of bauhaus.info that are reachable without signing in.

### Does it change anything on bauhaus.info, or only read data?

It only reads. It looks things up on bauhaus.info and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.info/get-product
