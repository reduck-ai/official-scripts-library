# Get Glorious Gaming product

Automatically get Glorious Gaming product on gloriousgaming.com. Read one product of gloriousgaming.com's US store from its URL or its handle (the part after /products/), optionally a variant: its name, the price the page shows for the selected variant and the price before a discount when it is struck through, currency, images, the stock line of the selected variant ("Out of Stock") else the shipping line, the shipping line itself ("Free Shipping on orders over $99.99"), rating and review count, description, options, and every variant with its own price, price before discount, availability and SKU. Prices are in US dollars. A product that does not exist fails with a not_found error. The reviews themselves are not included.

- Site: gloriousgaming.com
- Address: `reduck/gloriousgaming.com/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gloriousgaming.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/get-product
```

## Input

- `url` (string, required): A product link of gloriousgaming.com (https://www.gloriousgaming.com/products/model-o-3-wireless-mouse) or its handle (model-o-3-wireless-mouse), as search-products and list_deals return.
- `variant` (string, optional): A variant id from variants, to read that variant's price and stock.

## Output

- `url` (string, required)
- `name` (string, required)
- `handle` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `selected_variant` (string | null, optional)

## FAQ

### What does "Get Glorious Gaming product" do?

Read one product of gloriousgaming.com's US store from its URL or its handle (the part after /products/), optionally a variant: its name, the price the page shows for the selected variant and the price before a discount when it is struck through, currency, images, the stock line of the selected variant ("Out of Stock") else the shipping line, the shipping line itself ("Free Shipping on orders over $99.99"), rating and review count, description, options, and every variant with its own price, price before discount, availability and SKU. Prices are in US dollars. A product that does not exist fails with a not_found error. The reviews themselves are not included.

### How do I automatically get Glorious Gaming product on gloriousgaming.com?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/get-product

### Is there a gloriousgaming.com API to get Glorious Gaming product?

You do not need one. "Get Glorious Gaming product" drives the real gloriousgaming.com pages in a browser, so it works whether or not gloriousgaming.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: variant.

### What does it return?

It returns url, name, brand, price, handle, images, rating, options, currency, delivery, variants, condition, list_price, description, availability, product_type, review_count, shipping_price, selected_variant.

### Do I need to be logged in to gloriousgaming.com?

No. It only uses pages of gloriousgaming.com that are reachable without signing in.

### Does it change anything on gloriousgaming.com, or only read data?

It only reads. It looks things up on gloriousgaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gloriousgaming.com/get-product
