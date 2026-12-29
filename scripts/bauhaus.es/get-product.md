# Get BAUHAUS Spain product

Automatically get BAUHAUS Spain product on bauhaus.es. Fetch one product of bauhaus.es, the Spanish DIY and garden store, from its link or its product number (as Search BAUHAUS Spain products returns them). Returns name, brand, EAN, pictures, price and struck-through price in euros with the unit and the dates they are for, stock online, the cost and time of home delivery (shipping_price is 0 when free), rating, its breakdown per star, the ten newest reviews in Spanish, the variants with their links, breadcrumb, highlights, description, technical attributes, documents and return policy. Pass zipCode (a Spanish postcode) to add the stock and pickup time of the BAUHAUS store closest to it, which ships_to names; without it ships_to is null and delivery is the one for mainland Spain and the Balearic Islands. availability is null when the product is not sold online and no store is chosen. A product that does not exist fails with an error that says so. Texts are in Spanish.

- Site: bauhaus.es
- Address: `reduck/bauhaus.es/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/get-product
```

## Input

- `id` (string, optional): The product number ("Nº de prod."), for example 24786081, or Set-Z03260213 for a set. It is used when both are given.
- `url` (string, optional): The link of the product page, for example https://www.bauhaus.es/taladros-percutores/bosch-professional-taladro-percutor-gsb-13-re/p/24786081. Give url or id.
- `zipCode` (string, optional): A Spanish postcode: the BAUHAUS store closest to it is chosen, and its stock and pickup time are given.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, VAT included, for the unit of price_unit.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the shop's quantity discount, with the price from each quantity on. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery lines: time, cost and method. Null when the product is not sold online.
- `ships_to` (string | null, required): The BAUHAUS store the page names, for example "BAUHAUS Madrid-Plenilunio". Null when none is chosen.
- `condition` (string | null, required): Null: the page states none.
- `availability` (string | null, required): The stock line of the first option the shopper can get: online, else the chosen store. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery adds to the price. 0 when free. Null when the product is not sold online.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `options` (array, optional): The variants the page offers, each a product of its own.
- `reviews` (array | null, optional): The ten newest reviews, as the page lists them first. Null when they could not be read.
- `savings` (string | null, optional): For example "Ahorras: 20,- €".
- `subtitle` (string | null, optional)
- `documents` (array, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_text` (string | null, optional)
- `price_unit` (string | null, optional)
- `unit_price` (string | null, optional): For example "(1 Caja = 23,04 €)".
- `description` (string | null, optional)
- `energy_class` (string | null, optional)
- `return_policy` (string | null, optional)
- `price_validity` (string | null, optional): The dates of a promotional price, as the page writes them.
- `shipping_method` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of ratings per star.
- `scope_of_delivery` (string | null, optional)
- `availability_store` (string | null, optional): The chosen store and its stock line. Null without zipCode.
- `availability_online` (string | null, optional)

## FAQ

### What does "Get BAUHAUS Spain product" do?

Fetch one product of bauhaus.es, the Spanish DIY and garden store, from its link or its product number (as Search BAUHAUS Spain products returns them). Returns name, brand, EAN, pictures, price and struck-through price in euros with the unit and the dates they are for, stock online, the cost and time of home delivery (shipping_price is 0 when free), rating, its breakdown per star, the ten newest reviews in Spanish, the variants with their links, breadcrumb, highlights, description, technical attributes, documents and return policy. Pass zipCode (a Spanish postcode) to add the stock and pickup time of the BAUHAUS store closest to it, which ships_to names; without it ships_to is null and delivery is the one for mainland Spain and the Balearic Islands. availability is null when the product is not sold online and no store is chosen. A product that does not exist fails with an error that says so. Texts are in Spanish.

### How do I automatically get BAUHAUS Spain product on bauhaus.es?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/get-product

### Is there a bauhaus.es API to get BAUHAUS Spain product?

You do not need one. "Get BAUHAUS Spain product" drives the real bauhaus.es pages in a browser, so it works whether or not bauhaus.es offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, pickup, rating, options, reviews, savings, currency, delivery, ships_to, subtitle, condition, documents, attributes, breadcrumb, highlights, list_price, price_text, price_unit, unit_price, description, availability, energy_class, review_count, return_policy, price_validity, shipping_price, shipping_method, rating_breakdown, scope_of_delivery, availability_store, availability_online.

### Do I need to be logged in to bauhaus.es?

No. It only uses pages of bauhaus.es that are reachable without signing in.

### Does it change anything on bauhaus.es, or only read data?

It only reads. It looks things up on bauhaus.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.es/get-product
