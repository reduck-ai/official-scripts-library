# Get Coppel Argentina product

Automatically get Coppel Argentina product on coppel.com.ar. Read one product of Coppel Argentina (coppel.com.ar) from its link or its product id, as Search Coppel Argentina products returns them: name, brand, product code, price in Argentine pesos, the struck-through price before a discount, the discount for paying in one payment (coupon, never included in price), stock line, seller, all its pictures, category path, description and specifications. zipCode sets the postcode for delivery; without it the store uses 1428 (Buenos Aires). delivery, shipping_price and ships_to are the home delivery option of the page for that place. A product out of stock keeps its price, with in_stock false and no delivery. Coppel shows no rating or review, so those fields are null. An unknown link or id fails with cause "not_found", a postcode of no place with cause "unknown_zip".

- Site: coppel.com.ar
- Address: `reduck/coppel.com.ar/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Give url or id.
- `url` (string, optional): The link of the product page, e.g. https://www.coppel.com.ar/heladera-...-654213/p.
- `zipCode` (string, optional): A postcode of Argentina, 4 digits, e.g. "5000" (Córdoba), for delivery, shipping_price, ships_to and availability. Without it, the store uses 1428 (Buenos Aires).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the words of the page, for example "+15% OFF en 1 pago de $705.499" (pay in one payment). price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery option of the page: its carrier, when it arrives and its cost, e.g. "Coppel Express - Llega en 24 hs hábiles - ¡Gratis!". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, e.g. "Ciudad Autónoma de Buenos Aires CP 1428". Null when the product is out of stock: its page has no delivery box.
- `condition` (string | null, required)
- `list_price` (number | null, required)
- `availability` (string | null, required): The stock line of the page ("¡Últimas unidades!", "Te avisaremos cuando haya stock" when it is out of stock), else when it arrives or where to pick it up.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery to ships_to adds to price. 0 when the page says it is free.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `specifications` (object, optional)

## FAQ

### What does "Get Coppel Argentina product" do?

Read one product of Coppel Argentina (coppel.com.ar) from its link or its product id, as Search Coppel Argentina products returns them: name, brand, product code, price in Argentine pesos, the struck-through price before a discount, the discount for paying in one payment (coupon, never included in price), stock line, seller, all its pictures, category path, description and specifications. zipCode sets the postcode for delivery; without it the store uses 1428 (Buenos Aires). delivery, shipping_price and ships_to are the home delivery option of the page for that place. A product out of stock keeps its price, with in_stock false and no delivery. Coppel shows no rating or review, so those fields are null. An unknown link or id fails with cause "not_found", a postcode of no place with cause "unknown_zip".

### How do I automatically get Coppel Argentina product on coppel.com.ar?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product

### Is there a coppel.com.ar API to get Coppel Argentina product?

You do not need one. "Get Coppel Argentina product" drives the real coppel.com.ar pages in a browser, so it works whether or not coppel.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, coupon, images, rating, seller, category, currency, delivery, in_stock, ships_to, condition, reference, breadcrumb, list_price, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to coppel.com.ar?

No. It only uses pages of coppel.com.ar that are reachable without signing in.

### Does it change anything on coppel.com.ar, or only read data?

It only reads. It looks things up on coppel.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com.ar/get-product
