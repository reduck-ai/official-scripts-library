# Get Nothing US store product

Automatically get Nothing US store product on nothing.tech. Read one product of the Nothing US store (us.nothing.tech) from its link or its handle (the last part of /products/<handle>, as list_deals gives it): name, brand, type, description, link, pictures, its options (colour, capacity) with their values, and every variant with its id, SKU, options, price, price before discount (when above the price), currency and stock, plus the variant the link selects (by ?variant= or by its option values) or the one the page shows first. The store shows no ratings or reviews on its product pages. A handle or link the store does not know fails with an error that says so.

- Site: nothing.tech
- Address: `reduck/nothing.tech/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nothing.tech/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nothing.tech/get-product
```

## Input

- `url` (string, optional): A Nothing US product link, e.g. https://us.nothing.tech/products/phone-3?Colour=Black&Capacity=16%2B512GB or ...?variant=<id>. Takes precedence over product_id.
- `product_id` (string, optional): The handle of the product (the part after /products/), e.g. ear-3a.

## Output

- `url` (string, required)
- `title` (string | null, required)
- `variants` (array, required)
- `product_id` (string, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Of the selected variant.
- `images` (array, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `available` (boolean | null, optional): Of the selected variant.
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Of the selected variant; null when not above the price.
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `selected_variant_id` (string | null, optional)

## FAQ

### What does "Get Nothing US store product" do?

Read one product of the Nothing US store (us.nothing.tech) from its link or its handle (the last part of /products/<handle>, as list_deals gives it): name, brand, type, description, link, pictures, its options (colour, capacity) with their values, and every variant with its id, SKU, options, price, price before discount (when above the price), currency and stock, plus the variant the link selects (by ?variant= or by its option values) or the one the page shows first. The store shows no ratings or reviews on its product pages. A handle or link the store does not know fails with an error that says so.

### How do I automatically get Nothing US store product on nothing.tech?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/get-product

### Is there a nothing.tech API to get Nothing US store product?

You do not need one. "Get Nothing US store product" drives the real nothing.tech pages in a browser, so it works whether or not nothing.tech offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns id, url, brand, price, title, images, options, currency, variants, available, image_url, list_price, product_id, description, product_type, selected_variant_id.

### Do I need to be logged in to nothing.tech?

No. It only uses pages of nothing.tech that are reachable without signing in.

### Does it change anything on nothing.tech, or only read data?

It only reads. It looks things up on nothing.tech and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nothing.tech/get-product
