# Get Trendyol product

Automatically get Trendyol product on trendyol.com. Get the details of one Trendyol Turkey product: price, seller, rating, attributes and variants with stock.

- Site: trendyol.com
- Address: `reduck/trendyol.com/get-product`
- Updated: 2026-12-16 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a product on trendyol.com from its id or link. You get the title, brand, price and struck-through price in Turkish lira, rating, seller, category, images, attributes and each variant with its stock and price. The text is in Turkish and the seller's long description is not included. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trendyol.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product
```

## Input

- `product` (string, required): The Trendyol product id (for example 685744930, the product_id of Search Trendyol products) or a trendyol.com product link.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in Turkish lira that the buy box asks, after its discounts.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5.
- `seller` (object | null, optional)
- `brand_id` (string | null, optional): Brand id that Search Trendyol products takes in brand_ids.
- `currency` (string | null, optional): TRY.
- `delivery` (string | null, optional): The estimated delivery line of the page, in Turkish, for Trendyol's default address (Şişli, İstanbul), for example Tahmini Yarın Kapında!. Null when the page drew no delivery line.
- `variants` (array, optional)
- `condition` (string | null, optional): Null: a Trendyol product page states no condition.
- `image_url` (string | null, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional): Struck-through price in Turkish lira, null when none.
- `availability` (string, optional)
- `review_count` (integer | null, optional): Number of ratings.
- `category_path` (array, optional): Category path from the top category down. The ids are the ones Search Trendyol products takes in category_ids.
- `comment_count` (integer | null, optional): Number of ratings with a written comment.
- `free_shipping` (boolean | null, optional)
- `favorite_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the offer of the buy box ships free; null otherwise, as the page shows no delivery fee (only a free-shipping threshold).

## FAQ

### What does "Get Trendyol product" do?

Fetch one Trendyol Turkey (trendyol.com) product by its id (the product_id of Search Trendyol products) or by its trendyol.com product link. Returns title, brand, price, list_price, currency, rating, review_count, comment_count, favorite_count, availability, seller (name, id, score), free_shipping, shipping_price (0 when the offer ships free), delivery (the estimated delivery line for Trendyol's default address in İstanbul, null when the page draws none), condition (always null: Trendyol states none), category_path, image_url and images, attributes and variants (each with its value, stock and price). Prices are in Turkish lira from the Turkish storefront, whatever the country of the browser; price is what the buy box asks after its discounts, list_price the struck-through price. Text is in Turkish. The seller's long description is not included. An unknown id fails with an error that says so. When Trendyol refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Trendyol product on trendyol.com?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product

### Is there a trendyol.com API to get Trendyol product?

You do not need one. "Get Trendyol product" drives the real trendyol.com pages in a browser, so it works whether or not trendyol.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, seller, brand_id, currency, delivery, variants, condition, image_url, attributes, list_price, product_id, availability, review_count, category_path, comment_count, free_shipping, favorite_count, shipping_price.

### Do I need to be logged in to trendyol.com?

No. It only uses pages of trendyol.com that are reachable without signing in.

### Does it change anything on trendyol.com, or only read data?

It only reads. It looks things up on trendyol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trendyol.com/get-product
