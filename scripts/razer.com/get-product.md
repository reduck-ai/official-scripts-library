# Get Razer US store product

Automatically get Razer US store product on razer.com. Get one product of the Razer US store (razer.com) from its page URL or its part number (the id search-products returns): name, summary, description and feature bullets, price and the price before a discount in USD with the saving, stock status and level, rating and review count, categories, every picture, the specification table, delivery options, and its options (for example Color / Design and Model) with every variant, its part number, URL, price and stock. A part number that the store does not sell fails with a clear error.

- Site: razer.com
- Address: `reduck/razer.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product
```

## Input

- `id` (string, optional): Razer part number (SKU), e.g. RZ01-05240100-R3U1 (the id of a search-products item). Give url or id.
- `url` (string, optional): A product page of www.razer.com, e.g. https://www.razer.com/gaming-mice/razer-basilisk-v3-pro-35k/RZ01-05240100-R3U1 (the url of a search-products item). Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price the store sells it at now, in currency.
- `images` (array, required): Every picture of the gallery, main picture first, at its largest size.
- `options` (array, required): The option pickers of the page in order, e.g. Color / Design then Model.
- `currency` (string | null, required)
- `attributes` (object, required): The tech specs rows, name to value.
- `categories` (array, required)
- `variations` (array, required): Every variant of the product with its option values.
- `requested_id` (string, required)
- `feature_bullets` (array, required)
- `stock` (string | null, optional): inStock, lowStock, outOfStock, preOrderStock...
- `rating` (number | null, optional): Average rating out of 5.
- `summary` (string | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Regular price when the product is reduced, else null.
- `price_text` (string | null, optional): The price as the store writes it, e.g. US$129.99.
- `returnable` (boolean | null, optional)
- `description` (string | null, optional): The description as plain text.
- `purchasable` (boolean | null, optional)
- `stock_level` (integer | null, optional)
- `review_count` (integer | null, optional): The count of View All Reviews.
- `free_shipping` (boolean | null, optional)
- `savings_percent` (number | null, optional)
- `delivery_options` (array, optional)
- `base_product_name` (string | null, optional): Name of the product without its variant, e.g. Razer Basilisk V3 Pro 35K.

## FAQ

### What does "Get Razer US store product" do?

Get one product of the Razer US store (razer.com) from its page URL or its part number (the id search-products returns): name, summary, description and feature bullets, price and the price before a discount in USD with the saving, stock status and level, rating and review count, categories, every picture, the specification table, delivery options, and its options (for example Color / Design and Model) with every variant, its part number, URL, price and stock. A part number that the store does not sell fails with a clear error.

### How do I automatically get Razer US store product on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product

### Is there a razer.com API to get Razer US store product?

You do not need one. "Get Razer US store product" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, stock, images, rating, options, summary, currency, image_url, attributes, categories, list_price, price_text, returnable, variations, description, purchasable, stock_level, requested_id, review_count, free_shipping, feature_bullets, savings_percent, delivery_options, base_product_name.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It only reads. It looks things up on razer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/get-product
