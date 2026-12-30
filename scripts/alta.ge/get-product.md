# Get Alta product

Automatically get Alta product on alta.ge. Read one product of alta.ge (Alta, an electronics shop in Georgia) from its URL or its id (the number after -p at the end of the URL, also the id of Search Alta products). Returns id, url, name, brand, sku (the shop's code), category, categories, price in GEL (null when the page shows none, for an item out of stock), list_price (the struck price before the discount, null when there is none), monthly_installment, images, availability (the page's line that says the item is available in stores, or that the stock has run out; null for an item sold online only, whose page shows no stock line), stock_quantity, stores (the stores that have it, with address and hours), only_in_store (true when it cannot be bought online), variants (the other colours or versions, each with its own id and URL), badges, gifts, description and specs. The shop shows no ratings, reviews, coupons, delivery price or delivery place: those fields are null. An id or a link with no product, or a link that leads to another product, fails with an error.

- Site: alta.ge
- Address: `reduck/alta.ge/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alta.ge/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alta.ge/get-product
```

## Input

- `id` (string, optional): The product id, the number after -p at the end of its URL.
- `url` (string, optional): The product's URL on alta.ge, as Search Alta products returns it. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the site shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the site names no delivery place.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price before the discount, struck through beside the price. Null when the page strikes none.
- `availability` (string | null, required): The stock line of the page, in its words. Null when it shows none (an item sold online only).
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `gifts` (array, optional): Products given with this one.
- `specs` (array, optional)
- `badges` (array, optional)
- `stores` (array, optional)
- `category` (string | null, optional)
- `variants` (array, optional)
- `categories` (array, optional)
- `description` (string | null, optional)
- `only_in_store` (boolean, optional)
- `stock_quantity` (integer | null, optional): The number of items in stock, from the page's data.
- `monthly_installment` (number | null, optional): The monthly payment the page gives as a minimum, in GEL.

## FAQ

### What does "Get Alta product" do?

Read one product of alta.ge (Alta, an electronics shop in Georgia) from its URL or its id (the number after -p at the end of the URL, also the id of Search Alta products). Returns id, url, name, brand, sku (the shop's code), category, categories, price in GEL (null when the page shows none, for an item out of stock), list_price (the struck price before the discount, null when there is none), monthly_installment, images, availability (the page's line that says the item is available in stores, or that the stock has run out; null for an item sold online only, whose page shows no stock line), stock_quantity, stores (the stores that have it, with address and hours), only_in_store (true when it cannot be bought online), variants (the other colours or versions, each with its own id and URL), badges, gifts, description and specs. The shop shows no ratings, reviews, coupons, delivery price or delivery place: those fields are null. An id or a link with no product, or a link that leads to another product, fails with an error.

### How do I automatically get Alta product on alta.ge?

Ask an AI agent connected to Reduck to run reduck/alta.ge/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/get-product

### Is there a alta.ge API to get Alta product?

You do not need one. "Get Alta product" drives the real alta.ge pages in a browser, so it works whether or not alta.ge offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, gifts, price, specs, badges, coupon, images, rating, stores, category, currency, delivery, ships_to, variants, condition, categories, list_price, description, availability, review_count, only_in_store, shipping_price, stock_quantity, monthly_installment.

### Do I need to be logged in to alta.ge?

No. It only uses pages of alta.ge that are reachable without signing in.

### Does it change anything on alta.ge, or only read data?

It only reads. It looks things up on alta.ge and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alta.ge/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alta.ge/get-product
