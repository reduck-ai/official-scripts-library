# Get Best Denki Singapore product

Automatically get Best Denki Singapore product on bestdenki.com.sg. Read one product of bestdenki.com.sg (Best Denki Singapore) from its URL: name, brand line, SKU, price and price before the discount in Singapore dollars, stock, pictures, overview and the specifications table. The site shows no ratings, reviews or delivery price on a product page, so those fields are null. Best Denki may refuse browsers outside Singapore: run it through Singapore.

- Site: bestdenki.com.sg
- Address: `reduck/bestdenki.com.sg/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestdenki.com.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product
```

## Input

- `url` (string, required): A bestdenki.com.sg product page, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the product page shows no delivery line.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `sku` (string | null, optional)
- `stock` (string | null, optional)
- `labels` (array, optional)
- `overview` (string | null, optional)
- `full_name` (string | null, optional)
- `brand_line` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Best Denki Singapore product" do?

Read one product of bestdenki.com.sg (Best Denki Singapore) from its URL: name, brand line, SKU, price and price before the discount in Singapore dollars, stock, pictures, overview and the specifications table. The site shows no ratings, reviews or delivery price on a product page, so those fields are null. Best Denki may refuse browsers outside Singapore: run it through Singapore.

### How do I automatically get Best Denki Singapore product on bestdenki.com.sg?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product

### Is there a bestdenki.com.sg API to get Best Denki Singapore product?

You do not need one. "Get Best Denki Singapore product" drives the real bestdenki.com.sg pages in a browser, so it works whether or not bestdenki.com.sg offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, stock, images, labels, rating, currency, delivery, overview, condition, full_name, brand_line, list_price, price_text, product_id, availability, review_count, shipping_price, specifications, list_price_text.

### Do I need to be logged in to bestdenki.com.sg?

No. It only uses pages of bestdenki.com.sg that are reachable without signing in.

### Does it change anything on bestdenki.com.sg, or only read data?

It only reads. It looks things up on bestdenki.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestdenki.com.sg/get-product
