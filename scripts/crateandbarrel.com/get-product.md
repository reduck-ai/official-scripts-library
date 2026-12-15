# Get Crate & Barrel product

Automatically get Crate & Barrel product on crateandbarrel.com. Get a Crate & Barrel product: price, stock, delivery message, rating, images and its color and size variants.

- Site: crateandbarrel.com
- Address: `reduck/crateandbarrel.com/get-product`
- Updated: 2026-12-14 (v4)
- Author: Reduck AI (reduck)

## About

Use it to check the price or stock of a product on the US store. Give it the product id or link. Each variant comes with its own id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crateandbarrel.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product
```

## Input

- `product` (string, required): Product id (the number after /s in a product link, for example 216478) or the product link.

## Output

- `id` (string, required): Product id (SKU): the number after /s in the product link.
- `url` (string | null, required)
- `name` (string, required)
- `price` (number | null, required): Current price in USD.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required): USD. Null when price is null.
- `variants` (array, required): The products of its family that the site's search lists with it, each its own product id. Often only this product: the other sizes and colors of a family are not all listed.
- `condition` (null, required): Always null: Crate & Barrel sells new products and shows no condition.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the site gives the product free shipping. Null otherwise: the site's delivery price depends on the order (free from $79 on many items, a fee for furniture).
- `brand` (string | null, optional)
- `colors` (array, optional)
- `is_new` (boolean | null, optional)
- `category` (string | null, optional)
- `family_id` (string | null, optional): The id of its family of sizes and colors.
- `list_price` (number | null, optional): Regular price in USD. Higher than price when the product is reduced.
- `description` (string | null, optional)
- `price_label` (string | null, optional): The site's word for a reduced price, for example "Sale" or "Clearance". Null at the regular price.
- `stock_status` (array, optional): The stock codes the site's search gives for the product, for example InStock, Backorder, OutOfStock. Not a line the page writes.
- `free_shipping` (boolean | null, optional)

## FAQ

### What does "Get Crate & Barrel product" do?

Read one Crate & Barrel product (crateandbarrel.com, US) from its id or link, as the site's search gives it: name, price, regular price, price label (Sale, Clearance), pictures, rating, review count, free shipping, stock codes, brand, category, colors, description and family id. It gives no delivery date and no size options.

### How do I automatically get Crate & Barrel product on crateandbarrel.com?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product

### Is there a crateandbarrel.com API to get Crate & Barrel product?

You do not need one. "Get Crate & Barrel product" drives the real crateandbarrel.com pages in a browser, so it works whether or not crateandbarrel.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, colors, images, is_new, rating, category, currency, variants, condition, family_id, list_price, description, price_label, review_count, stock_status, free_shipping, shipping_price.

### Do I need to be logged in to crateandbarrel.com?

No. It only uses pages of crateandbarrel.com that are reachable without signing in.

### Does it change anything on crateandbarrel.com, or only read data?

It only reads. It looks things up on crateandbarrel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crateandbarrel.com/get-product
