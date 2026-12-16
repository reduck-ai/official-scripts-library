# Get Skullcandy US product

Automatically get Skullcandy US product on skullcandy.com. Read one product of Skullcandy's US store (www.skullcandy.com) from its URL or its handle (the last part of the URL, e.g. crusher-720-headphones, as search-products and list_deals return it), optionally for one variant. Returns every field of its page: name, subtitle, description, brand, type, tags, product id, the selected variant's id and SKU, price and price before the discount in USD, discount label (e.g. "-42%"), availability, the options (e.g. Color) with their values, every variant with its SKU, price, price before discount, availability and picture, the pictures, the breadcrumb, and the review block the page shows: rating out of 5, review count, review summary and the reviews it lists (about 10 of them). A URL or handle that is not a product of the store fails with a user error.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/get-product
```

## Input

- `url` (string, optional): Product page on www.skullcandy.com, e.g. https://www.skullcandy.com/products/crusher-720-headphones.
- `handle` (string, optional): Product handle, the last part of its URL, e.g. crusher-720-headphones.
- `variant_id` (string, optional): A variant id from variants, to read the page for that variant (color). Default: the variant in the URL, or the page's default.

## Output

- `url` (string, required): The product page read.
- `name` (string | null, required)
- `price` (number | null, required): In USD, as the page shows it for the selected variant.
- `handle` (string | null, required)
- `variants` (array, required)
- `list_price` (number | null, required): Crossed-out price in USD; null when not reduced.
- `product_id` (string | null, required)
- `sku` (string | null, optional): Of the selected variant.
- `tags` (array, optional)
- `type` (string | null, optional)
- `brand` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Average out of 5; null when the page shows no review block.
- `options` (array, optional)
- `reviews` (array, optional): The reviews the page lists with it (a few of review_count).
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `subtitle` (string | null, optional)
- `available` (boolean | null, optional): At least one variant can be ordered.
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `deal_label` (string | null, optional): e.g. "-42%".
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional)
- `review_count` (integer | null, optional)
- `review_summary` (string | null, optional): The summary of the reviews the page shows.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Skullcandy US product" do?

Read one product of Skullcandy's US store (www.skullcandy.com) from its URL or its handle (the last part of the URL, e.g. crusher-720-headphones, as search-products and list_deals return it), optionally for one variant. Returns every field of its page: name, subtitle, description, brand, type, tags, product id, the selected variant's id and SKU, price and price before the discount in USD, discount label (e.g. "-42%"), availability, the options (e.g. Color) with their values, every variant with its SKU, price, price before discount, availability and picture, the pictures, the breadcrumb, and the review block the page shows: rating out of 5, review count, review summary and the reviews it lists (about 10 of them). A URL or handle that is not a product of the store fails with a user error.

### How do I automatically get Skullcandy US product on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/get-product

### Is there a skullcandy.com API to get Skullcandy US product?

You do not need one. "Get Skullcandy US product" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, variant_id.

### What does it return?

It returns sku, url, name, tags, type, brand, price, handle, images, rating, options, reviews, currency, in_stock, subtitle, variants, available, image_url, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, review_count, review_summary, list_price_text.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It only reads. It looks things up on skullcandy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/get-product
