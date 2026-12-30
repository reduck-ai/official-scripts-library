# Get Bonami.cz product

Automatically get Bonami.cz product on bonami.cz. Read one product of the Czech home and furniture shop Bonami.cz from its URL (www.bonami.cz/p/...) or its slug: id, name, brand, product type, short parameters, EAN, categories, price in CZK, the struck-through original price when the page shows one ("Původně"), the price with the current discount code when the page shows it ("s kódem") with the code and its end, the page's price text, gallery pictures, stock line (for example "Skladem 2 ks, doručíme ihned") and the note under it, rating out of 5 with its count and the reviews the page holds, colour or size variants with their URLs, a short description, the home delivery line as the page writes it with its first price, and the pickup line. Delivery is a promise for the Czech Republic: ships_to is null. A URL that does not open a product page is refused.

- Site: bonami.cz
- Address: `reduck/bonami.cz/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonami.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonami.cz/get-product
```

## Input

- `url` (string, required): The product's URL (https://www.bonami.cz/p/<slug>), as Search Bonami.cz products returns it, or its slug.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without a discount code.
- `coupon` (string | null, required): The page's discount-code line, as it writes it ("Sleva 15 % s kódem CHRISTMAS"): what the shopper types at checkout to pay code_price. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (null, required)
- `condition` (null, required)
- `list_price` (number | null, required): The struck-through original price ("Původně"), when the page shows one.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first home delivery option the page lists ("Od 95 Kč").
- `ean` (string | null, optional)
- `code` (string | null, optional)
- `brand` (string | null, optional)
- `pickup` (string | null, optional)
- `reviews` (array, optional)
- `variants` (array, optional)
- `categories` (array, optional)
- `code_price` (number | null, optional): The price with the current discount code, as the page shows it ("1 580 Kč s kódem"). Null when the page shows none.
- `parameters` (string | null, optional)
- `price_text` (string | null, optional)
- `stock_note` (string | null, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `code_expires_at` (string | null, optional)

## FAQ

### What does "Get Bonami.cz product" do?

Read one product of the Czech home and furniture shop Bonami.cz from its URL (www.bonami.cz/p/...) or its slug: id, name, brand, product type, short parameters, EAN, categories, price in CZK, the struck-through original price when the page shows one ("Původně"), the price with the current discount code when the page shows it ("s kódem") with the code and its end, the page's price text, gallery pictures, stock line (for example "Skladem 2 ks, doručíme ihned") and the note under it, rating out of 5 with its count and the reviews the page holds, colour or size variants with their URLs, a short description, the home delivery line as the page writes it with its first price, and the pickup line. Delivery is a promise for the Czech Republic: ships_to is null. A URL that does not open a product page is refused.

### How do I automatically get Bonami.cz product on bonami.cz?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/get-product

### Is there a bonami.cz API to get Bonami.cz product?

You do not need one. "Get Bonami.cz product" drives the real bonami.cz pages in a browser, so it works whether or not bonami.cz offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, code, name, brand, price, coupon, images, pickup, rating, reviews, currency, delivery, ships_to, variants, condition, categories, code_price, list_price, parameters, price_text, stock_note, description, availability, product_type, review_count, shipping_price, code_expires_at.

### Do I need to be logged in to bonami.cz?

No. It only uses pages of bonami.cz that are reachable without signing in.

### Does it change anything on bonami.cz, or only read data?

It only reads. It looks things up on bonami.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonami.cz/get-product
