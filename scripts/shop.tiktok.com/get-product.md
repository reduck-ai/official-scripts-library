# Get TikTok Shop product

Automatically get TikTok Shop product on shop.tiktok.com. Get one product of the TikTok Shop US store (shop.tiktok.com/us) by its id or link: name, price range in USD, rating, review count, items sold, shop name and rating, categories, images, specifications, description, options (color, size) and every SKU with its price, list price, stock and options. Works signed out. A product TikTok Shop does not have fails with an error.

- Site: shop.tiktok.com
- Address: `reduck/shop.tiktok.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.tiktok.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/get-product
```

## Input

- `product` (string, required): The product id (1731736890298503661) or its shop.tiktok.com product link.

## Output

- `url` (string, required)
- `name` (string, required)
- `skus` (array, required)
- `product_id` (string, required)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `price_max` (number | null, optional)
- `price_min` (number | null, optional)
- `shop_name` (string | null, optional)
- `categories` (array, optional)
- `sold_count` (number | null, optional)
- `description` (string | null, optional)
- `shop_rating` (number | null, optional)
- `review_count` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get TikTok Shop product" do?

Get one product of the TikTok Shop US store (shop.tiktok.com/us) by its id or link: name, price range in USD, rating, review count, items sold, shop name and rating, categories, images, specifications, description, options (color, size) and every SKU with its price, list price, stock and options. Works signed out. A product TikTok Shop does not have fails with an error.

### How do I automatically get TikTok Shop product on shop.tiktok.com?

Ask an AI agent connected to Reduck to run reduck/shop.tiktok.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/get-product

### Is there a shop.tiktok.com API to get TikTok Shop product?

You do not need one. "Get TikTok Shop product" drives the real shop.tiktok.com pages in a browser, so it works whether or not shop.tiktok.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, skus, images, rating, options, currency, price_max, price_min, shop_name, categories, product_id, sold_count, description, shop_rating, review_count, specifications.

### Do I need to be logged in to shop.tiktok.com?

No. It only uses pages of shop.tiktok.com that are reachable without signing in.

### Does it change anything on shop.tiktok.com, or only read data?

It only reads. It looks things up on shop.tiktok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.tiktok.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.tiktok.com/get-product
