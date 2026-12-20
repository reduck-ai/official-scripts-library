# Get Americanas product

Automatically get Americanas product on americanas.com.br. Fetch one Americanas (americanas.com.br) product page by its URL, as search-products returns it: SKU id, product id, name, brand, price (the first price the page shows, the Pix price when there is one), list price, discount, currency, images, stock, rating and review count, seller, condition, GTIN, breadcrumb, description, specifications, the variants (colour, size) with the selected one and the link of each, and the extended warranty options. Prices are in Brazilian reais. Delivery needs a postcode on this page, so delivery and shipping_price are null. A link to a product the store no longer has fails with a not-found error.

- Site: americanas.com.br
- Address: `reduck/americanas.com.br/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanas.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/get-product
```

## Input

- `url` (string, required): The product page link, for example https://www.americanas.com.br/headphone-bluetooth-hb200-bege-pulse---ph443-8870362/p (the url of a search-products item).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price the page shows: the Pix price when the store gives one.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (array, optional)
- `discount_percent` (integer | null, optional)
- `warranty_options` (array, optional)

## FAQ

### What does "Get Americanas product" do?

Fetch one Americanas (americanas.com.br) product page by its URL, as search-products returns it: SKU id, product id, name, brand, price (the first price the page shows, the Pix price when there is one), list price, discount, currency, images, stock, rating and review count, seller, condition, GTIN, breadcrumb, description, specifications, the variants (colour, size) with the selected one and the link of each, and the extended warranty options. Prices are in Brazilian reais. Delivery needs a postcode on this page, so delivery and shipping_price are null. A link to a product the store no longer has fails with a not-found error.

### How do I automatically get Americanas product on americanas.com.br?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/get-product

### Is there a americanas.com.br API to get Americanas product?

You do not need one. "Get Americanas product" drives the real americanas.com.br pages in a browser, so it works whether or not americanas.com.br offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, price, images, rating, seller, currency, delivery, in_stock, variants, condition, breadcrumb, list_price, product_id, description, availability, review_count, shipping_price, specifications, discount_percent, warranty_options.

### Do I need to be logged in to americanas.com.br?

No. It only uses pages of americanas.com.br that are reachable without signing in.

### Does it change anything on americanas.com.br, or only read data?

It only reads. It looks things up on americanas.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanas.com.br/get-product
