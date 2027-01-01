# Get an Aelfric Eden product

Automatically get an Aelfric Eden product on aelfriceden.com. Get one product of the Aelfric Eden store (aelfriceden.com) from its link or handle: name, price shown for the selected option, struck-through price, discount label, current promotion code line, pictures, options (style, colour, size) and each variant with its price and whether it can be bought. Prices are in US dollars. The page shows no product rating and no delivery line, so those fields are null.

- Site: aelfriceden.com
- Address: `reduck/aelfriceden.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aelfriceden.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/get-product
```

## Input

- `url` (string, required): A link such as https://www.aelfriceden.com/products/aelfric-eden-cartoon-dog-hoodie, or its handle (aelfric-eden-cartoon-dog-hoodie), as search-products returns.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `coupon` (string | null, optional)
- `handle` (string, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `available` (boolean, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get an Aelfric Eden product" do?

Get one product of the Aelfric Eden store (aelfriceden.com) from its link or handle: name, price shown for the selected option, struck-through price, discount label, current promotion code line, pictures, options (style, colour, size) and each variant with its price and whether it can be bought. Prices are in US dollars. The page shows no product rating and no delivery line, so those fields are null.

### How do I automatically get an Aelfric Eden product on aelfriceden.com?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/get-product

### Is there a aelfriceden.com API to get an Aelfric Eden product?

You do not need one. "Get an Aelfric Eden product" drives the real aelfriceden.com pages in a browser, so it works whether or not aelfriceden.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, price, coupon, handle, images, rating, options, currency, delivery, discount, ships_to, variants, available, condition, list_price, price_text, product_id, description, availability, product_type, review_count, shipping_price, list_price_text.

### Do I need to be logged in to aelfriceden.com?

No. It only uses pages of aelfriceden.com that are reachable without signing in.

### Does it change anything on aelfriceden.com, or only read data?

It only reads. It looks things up on aelfriceden.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aelfriceden.com/get-product
