# Get Carrefour Belgium product

Automatically get Carrefour Belgium product on carrefour.be. Read one Carrefour.be (Belgium) product page from its link or its 8-digit product id (as Search Carrefour Belgium products returns them): id, link, name, brand, price in euros with the struck-through price, unit price, how it is sold, badges, pictures, category path, description, and the promotion with its end date: the cart takes the promotion off, so price does not include it. Pass zipCode, a Belgian postcode, for the price, stock and delivery terms of home delivery there: the shop takes full addresses only, so ships_to names one address of that postcode. A postcode the shop does not deliver to fails with cause "not_delivered", an unknown one with "unknown_place". Without zipCode, the price is that of the online shop with no place chosen, and availability is "Indisponible" or null. The site shows no rating or review. An unknown product id fails with cause "not_found". Texts are in French.

- Site: carrefour.be
- Address: `reduck/carrefour.be/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.be/get-product
```

## Input

- `id` (string, optional)
- `url` (string, optional)
- `zipCode` (string, optional)

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `package` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `categories` (array, optional)
- `deal_label` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `deal_validity` (string | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Carrefour Belgium product" do?

Read one Carrefour.be (Belgium) product page from its link or its 8-digit product id (as Search Carrefour Belgium products returns them): id, link, name, brand, price in euros with the struck-through price, unit price, how it is sold, badges, pictures, category path, description, and the promotion with its end date: the cart takes the promotion off, so price does not include it. Pass zipCode, a Belgian postcode, for the price, stock and delivery terms of home delivery there: the shop takes full addresses only, so ships_to names one address of that postcode. A postcode the shop does not deliver to fails with cause "not_delivered", an unknown one with "unknown_place". Without zipCode, the price is that of the online shop with no place chosen, and availability is "Indisponible" or null. The site shows no rating or review. An unknown product id fails with cause "not_found". Texts are in French.

### How do I automatically get Carrefour Belgium product on carrefour.be?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/get-product

### Is there a carrefour.be API to get Carrefour Belgium product?

You do not need one. "Get Carrefour Belgium product" drives the real carrefour.be pages in a browser, so it works whether or not carrefour.be offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, package, currency, delivery, ships_to, condition, categories, deal_label, list_price, price_text, unit_price, description, availability, review_count, deal_validity, shipping_price.

### Do I need to be logged in to carrefour.be?

No. It only uses pages of carrefour.be that are reachable without signing in.

### Does it change anything on carrefour.be, or only read data?

It only reads. It looks things up on carrefour.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.be/get-product
