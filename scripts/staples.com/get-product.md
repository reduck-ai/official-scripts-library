# Get a Staples product

Automatically get a Staples product on staples.com. Get a Staples product: price, regular price, stock for delivery, rating, images, brand and seller.

- Site: staples.com
- Address: `reduck/staples.com/get-product`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Use it to check the price and stock of one product. Give the item number or the product link. You also get the item numbers of its variants, such as colors and sizes. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/staples.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/staples.com/get-product
```

## Input

- `product` (string, required): Staples item number (e.g. 2599373) or product page link (https://www.staples.com/.../product_2599373).

## Output

- `id` (string, optional): Staples item number.
- `url` (string, optional)
- `name` (string, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional): Regular price before savings.
- `availability` (string, optional)
- `review_count` (integer | null, optional)
- `variant_label` (string | null, optional): This item's variant, e.g. its color.
- `quantity_limit` (integer | null, optional)
- `variant_group_id` (string | null, optional): Id of the group of variants this item belongs to.
- `available_quantity` (integer | null, optional): Quantity the site shows in stock for delivery.

## FAQ

### What does "Get a Staples product" do?

Read one Staples product by item number or product link: name, price, regular price, stock for delivery, rating, images, brand, seller and the item numbers of its variants (colors, sizes).

### How do I automatically get a Staples product on staples.com?

Ask an AI agent connected to Reduck to run reduck/staples.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/get-product

### Is there a staples.com API to get a Staples product?

You do not need one. "Get a Staples product" drives the real staples.com pages in a browser, so it works whether or not staples.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, model, price, images, rating, seller, currency, variants, list_price, availability, review_count, variant_label, quantity_limit, variant_group_id, available_quantity.

### Do I need to be logged in to staples.com?

No. It only uses pages of staples.com that are reachable without signing in.

### Does it change anything on staples.com, or only read data?

It only reads. It looks things up on staples.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/staples.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/staples.com/get-product
