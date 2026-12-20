# Get Bash product

Automatically get Bash product on bash.com. Read one product of bash.com (South Africa) from its URL or its id (the part of the URL before /p, as Search Bash products returns it). Returns its name, brand, price in rand, price before the discount and discount percentage, badges, pictures, rating and review count with the reviews the page shows, the store that sells it, its sizes with the stock of each, its description and category path. A product that no longer exists fails with an error.

- Site: bash.com
- Address: `reduck/bash.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bash.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product
```

## Input

- `id` (string, optional): The product id from Search Bash products, such as nike-womens-court-vision-white-sneakers-130609abdi1. Give url or id.
- `url` (string, optional): The product page URL, such as https://bash.com/nike-womens-court-vision-white-sneakers-130609abdi1/p.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Not read yet: null. delivery_notes gives the site's delivery terms.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): Null: the page shows no stock line before a size is chosen; sizes gives the stock of each size.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Not read yet: null.
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `status` (string | null, optional)
- `reviews` (array, optional): The reviews the page shows first (5 at most).
- `sold_by` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `product_id` (integer | null, optional)
- `description` (string | null, optional)
- `delivery_notes` (array, optional)
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get Bash product" do?

Read one product of bash.com (South Africa) from its URL or its id (the part of the URL before /p, as Search Bash products returns it). Returns its name, brand, price in rand, price before the discount and discount percentage, badges, pictures, rating and review count with the reviews the page shows, the store that sells it, its sizes with the stock of each, its description and category path. A product that no longer exists fails with an error.

### How do I automatically get Bash product on bash.com?

Ask an AI agent connected to Reduck to run reduck/bash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product

### Is there a bash.com API to get Bash product?

You do not need one. "Get Bash product" drives the real bash.com pages in a browser, so it works whether or not bash.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, sizes, badges, images, rating, status, reviews, sold_by, currency, delivery, condition, categories, list_price, product_id, description, availability, review_count, delivery_notes, shipping_price, discount_percentage.

### Do I need to be logged in to bash.com?

No. It only uses pages of bash.com that are reachable without signing in.

### Does it change anything on bash.com, or only read data?

It only reads. It looks things up on bash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bash.com/get-product
