# Get Belsimpel product

Automatically get Belsimpel product on belsimpel.nl. Read one product of Belsimpel.nl (Dutch phone and accessories shop) from its URL or its id (the path Search Belsimpel products returns, for example apple-iphone-16/128gb-zwart). Returns its name, price in euros (the device alone, without a subscription), advice price, pictures, online stock line and delivery line as the page writes them (for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis"), shipping price (0 when the page says delivery is free), rating on Belsimpel's scale of 10 with the review count, brand, SKU and EAN when the page gives them, and the outlet offer when it shows one. Pass country to get the price, the delivery line and the shipping price for one of the 30 European countries Belsimpel delivers to; ships_to names the country the page is for, the Netherlands by default. A sold-out product has no delivery line, and can have no price. Fails with cause "not_found" when the page does not exist, and "country_not_served" for a country Belsimpel does not deliver to.

- Site: belsimpel.nl
- Address: `reduck/belsimpel.nl/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belsimpel.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product
```

## Input

- `url` (string, required): The product's URL on www.belsimpel.nl, or its id from Search Belsimpel products (for example apple-iphone-16/128gb-zwart).
- `country` (string, optional): The country to deliver to, as a two-letter code (for example NL, BE, DE, FR, GB). The price follows its VAT, the delivery line and price are for it. Belsimpel delivers to 30 European countries; another one is refused. The Netherlands when omitted.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The offers the page names "Actie" beside the product, each with its condition, in the page's words: a cashback to claim, a free product, a voucher (for example "Actie: Maak kans op €500,- shoptegoed! Schrijf een review op Tweakers.net en maak kans op een Belsimpel-voucher ter waarde van €500,-!"). Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line as the page writes it, followed by the delivery cost it gives for the country when it gives one, for example "Voor 23:59 uur besteld, maandag in huis - Verzending naar Duitsland kost € 1,95". Null when the product cannot be delivered now.
- `ships_to` (string | null, required): The delivery country the page names, in its words, for example "Nederland" or "Duitsland".
- `condition` (string | null, required): Null: the page states no condition apart from the name (for example "Refurbished" in it).
- `availability` (string | null, required): The online stock line as the page writes it, for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis" or "Tijdelijk uitverkocht".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery to that country adds to the price, 0 when the page says it is free. Null when the page gives none.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `list_price` (number | null, optional): The price the page shows before Belsimpel's own, with its label in list_price_label (for example "adviesprijs Samsung"). Null when it shows none.
- `price_text` (string | null, optional)
- `rating_max` (number | null, optional)
- `outlet_offer` (object | null, optional)
- `special_offers` (array, optional): Each "Actie" offer of the page, with the link to its conditions. Empty when the page shows none.
- `list_price_label` (string | null, optional)
- `store_availability` (string | null, optional): The stock line of Belsimpel's shop, as the page writes it (for example "Winkel: Op voorraad").

## FAQ

### What does "Get Belsimpel product" do?

Read one product of Belsimpel.nl (Dutch phone and accessories shop) from its URL or its id (the path Search Belsimpel products returns, for example apple-iphone-16/128gb-zwart). Returns its name, price in euros (the device alone, without a subscription), advice price, pictures, online stock line and delivery line as the page writes them (for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis"), shipping price (0 when the page says delivery is free), rating on Belsimpel's scale of 10 with the review count, brand, SKU and EAN when the page gives them, and the outlet offer when it shows one. Pass country to get the price, the delivery line and the shipping price for one of the 30 European countries Belsimpel delivers to; ships_to names the country the page is for, the Netherlands by default. A sold-out product has no delivery line, and can have no price. Fails with cause "not_found" when the page does not exist, and "country_not_served" for a country Belsimpel does not deliver to.

### How do I automatically get Belsimpel product on belsimpel.nl?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product

### Is there a belsimpel.nl API to get Belsimpel product?

You do not need one. "Get Belsimpel product" drives the real belsimpel.nl pages in a browser, so it works whether or not belsimpel.nl offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, list_price, price_text, rating_max, availability, outlet_offer, review_count, shipping_price, special_offers, list_price_label, store_availability.

### Do I need to be logged in to belsimpel.nl?

No. It only uses pages of belsimpel.nl that are reachable without signing in.

### Does it change anything on belsimpel.nl, or only read data?

It only reads. It looks things up on belsimpel.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belsimpel.nl/get-product
