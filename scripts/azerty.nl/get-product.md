# Get Azerty.nl product

Automatically get Azerty.nl product on azerty.nl. Read one Azerty.nl product from its page URL or its article number: name, subtitle, brand, EAN, category, price in euros with VAT (and without VAT, and the former price when the page shows one), pictures, delivery line, stock per location, rating and review count, labels, the notice the page shows, pros and cons, and the variants with their links. A product that no longer exists fails with cause "not_found".

- Site: azerty.nl
- Address: `reduck/azerty.nl/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/azerty.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/azerty.nl/get-product
```

## Input

- `id` (string, optional): The article number (Artikelnummer), for example 9524179 (the sku of Search Azerty.nl products). Used when url is not given.
- `url` (string, optional): The product page, for example https://azerty.nl/product/samsung-990-1tb-ssd/9524179 (the url of Search Azerty.nl products).

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price with 21% VAT, in euros.
- `coupon` (string | null, required): The offer that makes the product cheaper than its price (cashback, a discount code or a combination discount), in the shop's words. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example "Volgende werkdag in huis".
- `ships_to` (string | null, required): Null: the shop names no place for its delivery line, which holds for the Netherlands.
- `condition` (string | null, required)
- `availability` (string | null, required): The first stock line, with its location ("Raalte: 230 stuk(s) voorradig"), else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `cons` (array, optional)
- `gtin` (string | null, optional)
- `pros` (array, optional)
- `brand` (string | null, optional)
- `stock` (array, optional)
- `badges` (array, optional)
- `notice` (string | null, optional)
- `banners` (array, optional): The text of each banner of the product's page: a purchase limit, a running promotion with its dates.
- `category` (string | null, optional)
- `subtitle` (string | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `price_text` (string | null, optional)
- `price_excl_vat` (number | null, optional)

## FAQ

### What does "Get Azerty.nl product" do?

Read one Azerty.nl product from its page URL or its article number: name, subtitle, brand, EAN, category, price in euros with VAT (and without VAT, and the former price when the page shows one), pictures, delivery line, stock per location, rating and review count, labels, the notice the page shows, pros and cons, and the variants with their links. A product that no longer exists fails with cause "not_found".

### How do I automatically get Azerty.nl product on azerty.nl?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/get-product

### Is there a azerty.nl API to get Azerty.nl product?

You do not need one. "Get Azerty.nl product" drives the real azerty.nl pages in a browser, so it works whether or not azerty.nl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns sku, url, cons, gtin, name, pros, brand, price, stock, badges, coupon, images, notice, rating, banners, category, currency, delivery, ships_to, subtitle, variants, condition, list_price, price_text, availability, review_count, price_excl_vat, shipping_price.

### Do I need to be logged in to azerty.nl?

No. It only uses pages of azerty.nl that are reachable without signing in.

### Does it change anything on azerty.nl, or only read data?

It only reads. It looks things up on azerty.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/azerty.nl/get-product
