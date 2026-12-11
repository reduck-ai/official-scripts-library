# Get LG US product

Automatically get LG US product on lg.com. Read one product of the LG US store (lg.com/us) from its URL or its product id (for example MD08002920, as search-products returns it). Returns model, product id, UPC, name, description, price, price before discount and the discount as the page shows them, the labels of the product (for example "Top Deal"), stock, rating and review count, breadcrumb, pictures, key features, the spec table, and the variants of the product (for example its colors) with their own price, stock and URL.

- Site: lg.com
- Address: `reduck/lg.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product
```

## Input

- `url` (string, required): URL of the product page on www.lg.com/us, as search-products or list_deals return it.

## Output

- `url` (string, required)
- `name` (string, required)
- `model` (string, required): LG model number (SKU), for example LRFOC2606S.
- `price` (number | null, required)
- `images` (array, required)
- `labels` (array, required): The promotion labels of the product, for example Top Deal.
- `options` (array, required): The variants of the product (for example its colors), in the page order.
- `currency` (string | null, required)
- `attributes` (object, required): The spec table, row name to value.
- `breadcrumb` (array, required)
- `feature_bullets` (array, required)
- `upc` (string | null, optional)
- `rating` (number | null, optional)
- `videos` (array, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows a discount.
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock status code of the page (for example instock), with its message when it has one.
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): The discount as the page writes it, for example $200.00 OFF.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get LG US product" do?

Read one product of the LG US store (lg.com/us) from its URL or its product id (for example MD08002920, as search-products returns it). Returns model, product id, UPC, name, description, price, price before discount and the discount as the page shows them, the labels of the product (for example "Top Deal"), stock, rating and review count, breadcrumb, pictures, key features, the spec table, and the variants of the product (for example its colors) with their own price, stock and URL.

### How do I automatically get LG US product on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product

### Is there a lg.com API to get LG US product?

You do not need one. "Get LG US product" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns upc, url, name, model, price, images, labels, rating, videos, options, currency, in_stock, image_url, attributes, breadcrumb, list_price, price_text, product_id, description, availability, review_count, discount_label, feature_bullets, list_price_text.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It only reads. It looks things up on lg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/get-product
