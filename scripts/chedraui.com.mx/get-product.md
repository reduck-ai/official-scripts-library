# Get Chedraui product

Automatically get Chedraui product on chedraui.com.mx. Read one product of chedraui.com.mx (Mexico) from its URL or its id: name, brand, price and price before a discount in Mexican pesos, coupon (what to do to pay less: buy several, or use a payment service's code on a first purchase), unit of sale, pictures, seller, promotions, stock flag, rating and review count, category, EAN, description and specifications. Optional: a postal code for the price and stock of that area. A product that the site no longer has is refused.

- Site: chedraui.com.mx
- Address: `reduck/chedraui.com.mx/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chedraui.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products returns it. Give url or id.
- `url` (string, optional): The product's page, as search-products returns it (https://www.chedraui.com.mx/<name>-<id>/p).
- `zipCode` (string, optional): A Mexican postal code: price and stock for that area, as the site's address picker sets them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `sku` (string | null, optional)
- `unit` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price of one unit, without the coupon.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition: buy several ("Combo - 2x$199 en shampoos y acondicionadores Head & shoulders 650 ml Pantene 700 ml", two for 199 pesos; "3x2 - en Galletas Marinela...", three for the price of two), or use the code of a payment service on a first purchase with it ("Hasta 30% de descuento en tu primera compra con Kueski Pay Sin pago inicial. Cupón: ..."). With several, all of them, separated by a semicolon. The code is left out when the page does not draw it in time. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `available` (boolean, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional): Every promotion of the offer, those that do not lower its price included (free delivery, credit for a later purchase).
- `description` (string | null, optional)
- `availability` (string | null, optional): Null: the page draws no stock or delivery line for a product in stock.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Chedraui product" do?

Read one product of chedraui.com.mx (Mexico) from its URL or its id: name, brand, price and price before a discount in Mexican pesos, coupon (what to do to pay less: buy several, or use a payment service's code on a first purchase), unit of sale, pictures, seller, promotions, stock flag, rating and review count, category, EAN, description and specifications. Optional: a postal code for the price and stock of that area. A product that the site no longer has is refused.

### How do I automatically get Chedraui product on chedraui.com.mx?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/get-product

### Is there a chedraui.com.mx API to get Chedraui product?

You do not need one. "Get Chedraui product" drives the real chedraui.com.mx pages in a browser, so it works whether or not chedraui.com.mx offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, sku, url, name, unit, brand, price, coupon, images, rating, seller, category, currency, delivery, ships_to, available, condition, list_price, promotions, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to chedraui.com.mx?

No. It only uses pages of chedraui.com.mx that are reachable without signing in.

### Does it change anything on chedraui.com.mx, or only read data?

It only reads. It looks things up on chedraui.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chedraui.com.mx/get-product
