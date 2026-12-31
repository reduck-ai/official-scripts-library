# Get a CDON product

Automatically get a CDON product on cdon.se. Read one product of cdon.se (Sweden) from its URL or its id (the last part of its URL, as search-products returns it). Returns its name, brand, price in SEK, the previous lowest price when the page shows one, pictures, stock line ("I lager"), delivery dates, the seller that sells and ships it, how many other sellers offer it, its rating and review count, its specifications, EAN and SKU. A link to a product that is gone throws an error with cause not_found. CDON has no delivery place picker: ships_to is null and the page's delivery is for Sweden.

- Site: cdon.se
- Address: `reduck/cdon.se/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdon.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdon.se/get-product
```

## Input

- `id` (string, optional): The product's id, the last part of its URL, e.g. apple-airpods-pro-3-71a532a2829b5c39 (the id of search-products).
- `url` (string, optional): The product's URL on cdon.se, e.g. https://cdon.se/produkt/apple-airpods-pro-3-71a532a2829b5c39/.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `stock` (integer | null, optional)
- `seller` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `other_sellers` (string | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get a CDON product" do?

Read one product of cdon.se (Sweden) from its URL or its id (the last part of its URL, as search-products returns it). Returns its name, brand, price in SEK, the previous lowest price when the page shows one, pictures, stock line ("I lager"), delivery dates, the seller that sells and ships it, how many other sellers offer it, its rating and review count, its specifications, EAN and SKU. A link to a product that is gone throws an error with cause not_found. CDON has no delivery place picker: ships_to is null and the page's delivery is for Sweden.

### How do I automatically get a CDON product on cdon.se?

Ask an AI agent connected to Reduck to run reduck/cdon.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/get-product

### Is there a cdon.se API to get a CDON product?

You do not need one. "Get a CDON product" drives the real cdon.se pages in a browser, so it works whether or not cdon.se offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, stock, coupon, images, rating, seller, currency, delivery, ships_to, condition, list_price, price_text, breadcrumbs, description, availability, review_count, other_sellers, shipping_price, specifications, list_price_text, discount_percentage.

### Do I need to be logged in to cdon.se?

No. It only uses pages of cdon.se that are reachable without signing in.

### Does it change anything on cdon.se, or only read data?

It only reads. It looks things up on cdon.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdon.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdon.se/get-product
