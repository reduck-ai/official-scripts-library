# Get a Chicco USA product

Automatically get a Chicco USA product on chiccousa.com. Read one product of the Chicco USA shop (chiccousa.com) from its URL or its item number: id, url, name, price, price_text, list_price, coupon, promotions, currency, images, availability, in_stock, rating, review_count, rating_max, styles (each style of the product, which one is selected and whether it can be picked), description, and condition, shipping_price, delivery and ships_to, which the shop's pages never show and are null. coupon gives the promotion lines of the page, such as a promo code to type at checkout; price never includes them. A URL of a product family returns its default style. An item number the shop does not have fails with cause not_found. Prices are in US dollars; the shop names no delivery place.

- Site: chiccousa.com
- Address: `reduck/chiccousa.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chiccousa.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/get-product
```

## Input

- `id` (string, optional): The item number (Item No. on the page), e.g. 04087203430070. Used when url is not given.
- `url` (string, optional): The product page, as search-products gives it, e.g. https://www.chiccousa.com/shop-our-products/travel-systems/bravo-primo-cleartex-travel-system---somerset/04087203430070.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in US dollars, without any promo code.
- `images` (array, required)
- `currency` (string | null, required)
- `coupon` (string | null, optional): The promotion lines of the page, in its words, for example "Save 25% at checkout with code SAVE25", joined by " | ". price never includes them. Null when none.
- `rating` (number | null, optional): Average stars out of 5. Null when no one rated it.
- `styles` (array, optional)
- `delivery` (string | null, optional): Null: the page shows no delivery line.
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional): Null: the shop names no place; it delivers in the United States.
- `condition` (string | null, optional): Null: the shop sells new items and states no condition.
- `list_price` (number | null, optional): The struck-through price beside price. Null when the page strikes none.
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `rating_max` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, e.g. "In Stock".
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the page shows no delivery price.

## FAQ

### What does "Get a Chicco USA product" do?

Read one product of the Chicco USA shop (chiccousa.com) from its URL or its item number: id, url, name, price, price_text, list_price, coupon, promotions, currency, images, availability, in_stock, rating, review_count, rating_max, styles (each style of the product, which one is selected and whether it can be picked), description, and condition, shipping_price, delivery and ships_to, which the shop's pages never show and are null. coupon gives the promotion lines of the page, such as a promo code to type at checkout; price never includes them. A URL of a product family returns its default style. An item number the shop does not have fails with cause not_found. Prices are in US dollars; the shop names no delivery place.

### How do I automatically get a Chicco USA product on chiccousa.com?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/get-product

### Is there a chiccousa.com API to get a Chicco USA product?

You do not need one. "Get a Chicco USA product" drives the real chiccousa.com pages in a browser, so it works whether or not chiccousa.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, coupon, images, rating, styles, currency, delivery, in_stock, ships_to, condition, list_price, price_text, promotions, rating_max, description, availability, review_count, shipping_price.

### Do I need to be logged in to chiccousa.com?

No. It only uses pages of chiccousa.com that are reachable without signing in.

### Does it change anything on chiccousa.com, or only read data?

It only reads. It looks things up on chiccousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chiccousa.com/get-product
