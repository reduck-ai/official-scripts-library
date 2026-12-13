# Get Ray-Ban product

Automatically get Ray-Ban product on ray-ban.com. Get one Ray-Ban US product: price, frame, lenses, sizes, stock and delivery estimate.

- Site: ray-ban.com
- Address: `reduck/ray-ban.com/get-product`
- Updated: 2026-12-02 (v4)
- Author: Reduck AI (reduck)

## About

Give a product number or link. You get the model, the prices in US dollars, the promotion, the description, the frame and lens details, the stock count and the images. An unknown product number fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ray-ban.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/get-product
```

## Input

- `product` (string, required): Ray-Ban product number (the product_id of Search Ray-Ban products, e.g. 8056597959339) or a ray-ban.com product link.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `product_id` (string, required)
- `sku` (string | null, optional)
- `type` (string | null, optional)
- `frame` (object, optional)
- `model` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `stock` (integer | null, optional)
- `images` (array, optional)
- `lenses` (object, optional)
- `currency` (string, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `promo_badge` (string | null, optional)
- `can_add_to_bag` (boolean, optional)
- `delivery_estimate` (string | null, optional)

## FAQ

### What does "Get Ray-Ban product" do?

Get one product of the Ray-Ban US store (ray-ban.com/usa) by its product number or product link: model name and code, SKU, type, link, current price and struck-through price in US dollars, promotion, description, frame (colour, shape, material, gender), lenses (colour, treatment, polarized), sizes, stock count, whether it can be added to the bag, the delivery estimate and the images. An unknown product number fails with an error that says so.

### How do I automatically get Ray-Ban product on ray-ban.com?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/get-product

### Is there a ray-ban.com API to get Ray-Ban product?

You do not need one. "Get Ray-Ban product" drives the real ray-ban.com pages in a browser, so it works whether or not ray-ban.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, url, name, type, frame, model, price, sizes, stock, images, lenses, currency, list_price, product_id, description, promo_badge, can_add_to_bag, delivery_estimate.

### Do I need to be logged in to ray-ban.com?

No. It only uses pages of ray-ban.com that are reachable without signing in.

### Does it change anything on ray-ban.com, or only read data?

It only reads. It looks things up on ray-ban.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ray-ban.com/get-product
