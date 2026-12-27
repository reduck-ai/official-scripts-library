# Get bug.co.il product

Automatically get bug.co.il product on bug.co.il. Read one product of the Israeli electronics store BUG (bug.co.il) from its page URL, as Search bug.co.il products returns it: name, brand, price in shekels, the price before a discount, the Eilat price, its pictures, its sticker and promotion lines, its catalogue and manufacturer numbers, its colours (the selected one marked) and its stock line when the page shows one. A URL that the site does not know fails with not_found. The site shows no rating, reviews or delivery line: those fields are null.

- Site: bug.co.il
- Address: `reduck/bug.co.il/get-product`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bug.co.il/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bug.co.il/get-product
```

## Input

- `url` (string, required): The product page on bug.co.il, as Search bug.co.il products gives it (https://www.bug.co.il/brand/...), or its path.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required): The price shown, in shekels.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the site names no place; it delivers in Israel.
- `condition` (string | null, required)
- `availability` (string | null, required): What the page shows instead of the add-to-cart button (out of stock). Null when the item can be bought and the page shows no stock line.
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `sku` (string | null, optional)
- `badge` (string | null, optional): The sticker of the product, by its label (a sale name).
- `brand` (string | null, optional)
- `colors` (array, optional)
- `promotion` (string | null, optional): The promotion lines of the page, with their end date, as written.
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `price_text` (string | null, optional)
- `eilat_price` (number | null, optional): The price in Eilat (no VAT), as the page shows it.
- `manufacturer_sku` (string | null, optional)

## FAQ

### What does "Get bug.co.il product" do?

Read one product of the Israeli electronics store BUG (bug.co.il) from its page URL, as Search bug.co.il products returns it: name, brand, price in shekels, the price before a discount, the Eilat price, its pictures, its sticker and promotion lines, its catalogue and manufacturer numbers, its colours (the selected one marked) and its stock line when the page shows one. A URL that the site does not know fails with not_found. The site shows no rating, reviews or delivery line: those fields are null.

### How do I automatically get bug.co.il product on bug.co.il?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/get-product

### Is there a bug.co.il API to get bug.co.il product?

You do not need one. "Get bug.co.il product" drives the real bug.co.il pages in a browser, so it works whether or not bug.co.il offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, brand, price, colors, images, rating, currency, delivery, ships_to, condition, promotion, list_price, price_text, eilat_price, availability, review_count, shipping_price, manufacturer_sku.

### Do I need to be logged in to bug.co.il?

No. It only uses pages of bug.co.il that are reachable without signing in.

### Does it change anything on bug.co.il, or only read data?

It only reads. It looks things up on bug.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bug.co.il/get-product
