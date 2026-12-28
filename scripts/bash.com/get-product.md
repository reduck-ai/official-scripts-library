# Get Bash product

Automatically get Bash product on bash.com. Read one product of bash.com (South Africa) from its URL or its id (the part of the URL before /p, as Search Bash products returns it). Returns its name, brand, price in rand, coupon (the promotion to pay less, with its conditions and end date), price before the discount and discount percentage, badges, pictures, rating and review count with the reviews the page shows, the delivery lines of the page and whether delivery is free, the store that sells it, its sizes with the stock of each, its description and category path. With a South African post code (zipCode), also returns the shops near it that stock a size, with their distance and stock line; price and delivery do not depend on the place. A product that no longer exists, and a post code or a size that does not exist, fail with an error.

- Site: bash.com
- Address: `reduck/bash.com/get-product`
- Updated: 2026-12-27 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bash.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product
```

## Input

- `id` (string, optional): The product id from Search Bash products, such as nike-womens-court-vision-white-sneakers-130609abdi1. Give url or id.
- `url` (string, optional): The product page URL, such as https://bash.com/nike-womens-court-vision-white-sneakers-130609abdi1/p.
- `size` (string, optional): With zipCode, the size whose store stock to read, as sizes names it (for example 6). Omit for the size whose SKU the page shows first.
- `zipCode` (string, optional): A South African post code, such as 8001. Returns in stores the shops near it that stock the item. Price and delivery are the same for the whole country and do not change with it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The promotion that takes a step to pay less than price, in the page's words, with its conditions and end date, such as BUY 2 FOR R299 EACH. Several are joined by a semicolon. Null when the page shows none, or only a discount that price already has.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery lines the page draws, in its words. Null when it draws none.
- `ships_to` (string | null, required): Null: the page names no place for its delivery, which is the same for all of South Africa.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The delivery lines, as the page shows no stock line for online orders. Null when no size is available or the page draws no delivery line; sizes gives the stock of each size.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says the item has free delivery. Null otherwise: the page then gives no price, only the basket amount from which delivery is free.
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `status` (string | null, optional)
- `stores` (array | null, optional): With zipCode, the shops near it that stock the size, nearest first. Null without zipCode, or when the page has no in-store check.
- `reviews` (array, optional): The reviews the page shows first (5 at most).
- `sold_by` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `product_id` (integer | null, optional)
- `promotions` (array, optional): Every promotion box of the page, also one whose discount is already in price.
- `description` (string | null, optional)
- `stores_near` (string | null, optional): The place the page set from zipCode, such as Cape Town, 8001, South Africa.
- `stores_size` (string | null, optional): The size that stores is about.
- `delivery_notes` (array, optional)
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get Bash product" do?

Read one product of bash.com (South Africa) from its URL or its id (the part of the URL before /p, as Search Bash products returns it). Returns its name, brand, price in rand, coupon (the promotion to pay less, with its conditions and end date), price before the discount and discount percentage, badges, pictures, rating and review count with the reviews the page shows, the delivery lines of the page and whether delivery is free, the store that sells it, its sizes with the stock of each, its description and category path. With a South African post code (zipCode), also returns the shops near it that stock a size, with their distance and stock line; price and delivery do not depend on the place. A product that no longer exists, and a post code or a size that does not exist, fail with an error.

### How do I automatically get Bash product on bash.com?

Ask an AI agent connected to Reduck to run reduck/bash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product

### Is there a bash.com API to get Bash product?

You do not need one. "Get Bash product" drives the real bash.com pages in a browser, so it works whether or not bash.com offers an API for this.

### What information do I need to provide?

Optional: id, url, size, zipCode.

### What does it return?

It returns id, url, name, brand, price, sizes, badges, coupon, images, rating, status, stores, reviews, sold_by, currency, delivery, ships_to, condition, categories, list_price, product_id, promotions, description, stores_near, stores_size, availability, review_count, delivery_notes, shipping_price, discount_percentage.

### Do I need to be logged in to bash.com?

No. It only uses pages of bash.com that are reachable without signing in.

### Does it change anything on bash.com, or only read data?

It only reads. It looks things up on bash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bash.com/get-product
