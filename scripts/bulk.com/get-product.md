# Get Bulk product

Automatically get Bulk product on bulk.com. Read one product of Bulk's UK store (bulk.com/uk) from its URL, as Search Bulk products gives it, with the variant its options select (flavour, size). Returns its name, SKU and variant SKU, price and price before the discount in pounds, the saving and sale text, pictures, stock, delivery line and free-delivery threshold, rating and review count, its options and every variant with its price and stock, short description, and the reviews the page shows (5, newest first) with the total number of reviews. A URL of a product that no longer exists is refused.

- Site: bulk.com
- Address: `reduck/bulk.com/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bulk.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bulk.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.bulk.com/uk/products/pure-whey-protein/bpb-wpc8-0000, with its ?o= variant from Search Bulk products or from variants of an earlier call. Without ?o= the page's default variant.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required): The heading of the page, with the selected variant when the URL names one.
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5; null when nobody rated it.
- `options` (array, required)
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `variants` (array, required): Every variant of the product, with its own URL for this script.
- `condition` (string | null, required): Null: Bulk sells new products and states no condition.
- `availability` (string | null, required): The delivery line of the page, e.g. "Order now for delivery on Wednesday".
- `review_count` (integer | null, required): The count beside the rating, as a number: the page rounds it above 1,000 ("(23.7k)" is 23700).
- `shipping_price` (number | null, required): Null: the page gives no delivery price, only free delivery above a basket amount (free_delivery).
- `saving` (string | null, optional): e.g. "Save £6.00".
- `in_stock` (boolean | null, optional)
- `sale_text` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price; null when the page shows none.
- `variant_sku` (string | null, optional): The SKU of the selected variant.
- `free_delivery` (string | null, optional): e.g. "Free Delivery on orders over £49.00".
- `reviews_total` (integer | null, optional): The total of the reviews panel, which pages 5 at a time; it can differ from review_count, which counts all ratings.
- `short_description` (string | null, optional)
- `review_count_label` (string | null, optional)

## FAQ

### What does "Get Bulk product" do?

Read one product of Bulk's UK store (bulk.com/uk) from its URL, as Search Bulk products gives it, with the variant its options select (flavour, size). Returns its name, SKU and variant SKU, price and price before the discount in pounds, the saving and sale text, pictures, stock, delivery line and free-delivery threshold, rating and review count, its options and every variant with its price and stock, short description, and the reviews the page shows (5, newest first) with the total number of reviews. A URL of a product that no longer exists is refused.

### How do I automatically get Bulk product on bulk.com?

Ask an AI agent connected to Reduck to run reduck/bulk.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/get-product

### Is there a bulk.com API to get Bulk product?

You do not need one. "Get Bulk product" drives the real bulk.com pages in a browser, so it works whether or not bulk.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, images, rating, saving, options, reviews, currency, delivery, in_stock, variants, condition, sale_text, list_price, variant_sku, availability, review_count, free_delivery, reviews_total, shipping_price, short_description, review_count_label.

### Do I need to be logged in to bulk.com?

No. It only uses pages of bulk.com that are reachable without signing in.

### Does it change anything on bulk.com, or only read data?

It only reads. It looks things up on bulk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bulk.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bulk.com/get-product
