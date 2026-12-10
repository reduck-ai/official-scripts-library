# Get a Daily Steals product

Automatically get a Daily Steals product on dailysteals.com. Reads one product of Daily Steals (dailysteals.com), a US deals shop, from its URL or its id (from search-products): title, brand, SKU, description, sale price (and the range when its options differ in price), MSRP and the amount saved, stock, the options to choose (name and values), pictures, rating and review count, as the product page gives them. A product that does not exist fails with a user error.

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/get-product
```

## Input

- `id` (string, optional): The product id from search-products. Give url or id.
- `url` (string, optional): The product page, https://dailysteals.com/products/<name>.html, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `title` (string, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Sale price; the lowest one when the options differ in price.
- `saved` (number | null, optional): The amount the page says is saved.
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `price_max` (number | null, optional): Highest sale price among the options, when the page shows a range; else null.
- `list_price` (number | null, optional): Price before the discount, which the site labels MSRP.
- `description` (string | null, optional)
- `purchasable` (boolean | null, optional)
- `stock_level` (integer | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get a Daily Steals product" do?

Reads one product of Daily Steals (dailysteals.com), a US deals shop, from its URL or its id (from search-products): title, brand, SKU, description, sale price (and the range when its options differ in price), MSRP and the amount saved, stock, the options to choose (name and values), pictures, rating and review count, as the product page gives them. A product that does not exist fails with a user error.

### How do I automatically get a Daily Steals product on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/get-product

### Is there a dailysteals.com API to get a Daily Steals product?

You do not need one. "Get a Daily Steals product" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, brand, price, saved, title, images, rating, options, currency, in_stock, image_url, price_max, list_price, description, purchasable, stock_level, review_count.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It only reads. It looks things up on dailysteals.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/get-product
