# Get a Gosselin Photo product

Automatically get a Gosselin Photo product on gosselinphoto.ca. Read one product of Gosselin Photo (gosselinphoto.ca, Canada) from its URL: name, brand, SKU, price in CAD and price before a discount, pictures, the online stock line, the delivery line, and its variants with their own prices and availability. Lines are in the site's words (French). A link to a product that no longer exists fails with an error that says so.

- Site: gosselinphoto.ca
- Address: `reduck/gosselinphoto.ca/get-product`
- Updated: 2026-12-18 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gosselinphoto.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/get-product
```

## Input

- `url` (string, required): The product's URL, as search-products or list_deals return it (https://gosselinphoto.ca/products/<handle>, optionally with ?variant=<id>).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the product page shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: the product page shows no review count.
- `shipping_price` (number | null, required): Not read yet: always null. The delivery line says when delivery is free.
- `id` (string, optional)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `handle` (string, optional)
- `pickup` (string | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional)
- `variant_id` (string | null, optional)

## FAQ

### What does "Get a Gosselin Photo product" do?

Read one product of Gosselin Photo (gosselinphoto.ca, Canada) from its URL: name, brand, SKU, price in CAD and price before a discount, pictures, the online stock line, the delivery line, and its variants with their own prices and availability. Lines are in the site's words (French). A link to a product that no longer exists fails with an error that says so.

### How do I automatically get a Gosselin Photo product on gosselinphoto.ca?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/get-product

### Is there a gosselinphoto.ca API to get a Gosselin Photo product?

You do not need one. "Get a Gosselin Photo product" drives the real gosselinphoto.ca pages in a browser, so it works whether or not gosselinphoto.ca offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, brand, price, handle, images, pickup, rating, currency, delivery, variants, condition, list_price, variant_id, availability, review_count, shipping_price.

### Do I need to be logged in to gosselinphoto.ca?

No. It only uses pages of gosselinphoto.ca that are reachable without signing in.

### Does it change anything on gosselinphoto.ca, or only read data?

It only reads. It looks things up on gosselinphoto.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gosselinphoto.ca/get-product
