# Get Media Expert product

Automatically get Media Expert product on mediaexpert.pl. Read one product of mediaexpert.pl, the Polish electronics shop, from the link of its page (as Search Media Expert products returns it). Returns its id, code (Kod), EAN, name, brand, price in złoty (the price with a promo code when the page shows one, with the price before the code, the code and its end date), list price, lowest price of the last 30 days, pictures, availability, rating, review count, condition, seller (Media Expert or a marketplace seller, with its cheapest delivery price, shipping line and recommendation rate), breadcrumb, key attributes, full specification, description, and the first 10 reviews the page shows. A link to a product that is gone fails with an error that says so.

- Site: mediaexpert.pl
- Address: `reduck/mediaexpert.pl/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediaexpert.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/get-product
```

## Input

- `url` (string, required): The link of the product's page on mediaexpert.pl, or its path (/telewizory-i-rtv/telewizory/...).

## Output

- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `code` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `product_id` (string, optional)
- `promo_code` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `specification` (array, optional)
- `key_attributes` (array, optional)
- `shipping_price` (number | null, optional)
- `price_before_code` (number | null, optional)
- `promo_code_valid_to` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)
- `seller_rating_percent` (number | null, optional)

## FAQ

### What does "Get Media Expert product" do?

Read one product of mediaexpert.pl, the Polish electronics shop, from the link of its page (as Search Media Expert products returns it). Returns its id, code (Kod), EAN, name, brand, price in złoty (the price with a promo code when the page shows one, with the price before the code, the code and its end date), list price, lowest price of the last 30 days, pictures, availability, rating, review count, condition, seller (Media Expert or a marketplace seller, with its cheapest delivery price, shipping line and recommendation rate), breadcrumb, key attributes, full specification, description, and the first 10 reviews the page shows. A link to a product that is gone fails with an error that says so.

### How do I automatically get Media Expert product on mediaexpert.pl?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/get-product

### Is there a mediaexpert.pl API to get Media Expert product?

You do not need one. "Get Media Expert product" drives the real mediaexpert.pl pages in a browser, so it works whether or not mediaexpert.pl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, url, code, name, brand, price, images, rating, seller, reviews, currency, delivery, condition, breadcrumb, list_price, product_id, promo_code, description, availability, review_count, specification, key_attributes, shipping_price, price_before_code, promo_code_valid_to, lowest_price_30_days, seller_rating_percent.

### Do I need to be logged in to mediaexpert.pl?

No. It only uses pages of mediaexpert.pl that are reachable without signing in.

### Does it change anything on mediaexpert.pl, or only read data?

It only reads. It looks things up on mediaexpert.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediaexpert.pl/get-product
