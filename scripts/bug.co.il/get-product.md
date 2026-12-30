# Get bug.co.il product

Automatically get bug.co.il product on bug.co.il. Read one product of the Israeli electronics store BUG (bug.co.il) from its page URL, as Search bug.co.il products returns it: name, brand, description, price in shekels, the price before a discount, the lower price for members of the store's free club (coupon, and member_price as a number), the Eilat price, its pictures, its sticker and promotion lines, its catalogue and manufacturer numbers, its colours (the selected one marked), its stock line or supply time, and whether delivery is free. An item out of stock has no price. A URL that the site does not know fails with not_found. The site shows no rating or reviews: those fields are null.

- Site: bug.co.il
- Address: `reduck/bug.co.il/get-product`
- Updated: 2026-12-29 (v2)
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
- `price` (number | null, required): The price that every shopper pays, in shekels. Null when the page shows none (an item out of stock).
- `coupon` (string | null, required): How to pay less than price, in the page's words: the price for members of the store's MyBug club, which is free to join ("★ 889 ₪ לחברי מועדון"). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The free-delivery mark ("משלוח חינם") and the supply time ("זמן אספקה 5 ימי עסקים."), each when the page shows it. Null when it shows neither, as for an item with free pickup only.
- `ships_to` (string | null, required): Null: the site names no place; it delivers in Israel.
- `condition` (string | null, required)
- `list_price` (number | null, required): The struck-through price, when the page shows one.
- `availability` (string | null, required): The stock line of an item that cannot be ordered ("חסר זמנית", out of stock for now). For one that can, its supply time, else its free delivery or pickup mark ("איסוף חינם").
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): 0 when the page marks delivery as free. Null when it shows no delivery price.
- `sku` (string | null, optional)
- `badge` (string | null, optional): The sticker of the product, by its label (a sale name).
- `brand` (string | null, optional)
- `colors` (array, optional)
- `promotion` (string | null, optional): The promotion lines of the page, with their end date, as written: a sale, a gift, a cashback, the terms of a club price.
- `price_text` (string | null, optional)
- `club_points` (string | null, optional): The line about the club points that the purchase earns.
- `description` (string | null, optional)
- `eilat_price` (number | null, optional): The price in Eilat (no VAT), as the page shows it.
- `member_price` (number | null, optional): The price in coupon, as a number, in shekels. Null when the page shows none.
- `manufacturer_sku` (string | null, optional)

## FAQ

### What does "Get bug.co.il product" do?

Read one product of the Israeli electronics store BUG (bug.co.il) from its page URL, as Search bug.co.il products returns it: name, brand, description, price in shekels, the price before a discount, the lower price for members of the store's free club (coupon, and member_price as a number), the Eilat price, its pictures, its sticker and promotion lines, its catalogue and manufacturer numbers, its colours (the selected one marked), its stock line or supply time, and whether delivery is free. An item out of stock has no price. A URL that the site does not know fails with not_found. The site shows no rating or reviews: those fields are null.

### How do I automatically get bug.co.il product on bug.co.il?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/get-product

### Is there a bug.co.il API to get bug.co.il product?

You do not need one. "Get bug.co.il product" drives the real bug.co.il pages in a browser, so it works whether or not bug.co.il offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, brand, price, colors, coupon, images, rating, currency, delivery, ships_to, condition, promotion, list_price, price_text, club_points, description, eilat_price, availability, member_price, review_count, shipping_price, manufacturer_sku.

### Do I need to be logged in to bug.co.il?

No. It only uses pages of bug.co.il that are reachable without signing in.

### Does it change anything on bug.co.il, or only read data?

It only reads. It looks things up on bug.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bug.co.il/get-product
