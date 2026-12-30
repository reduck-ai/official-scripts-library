# Get an AutoPower.bg car part

Automatically get an AutoPower.bg car part on autopower.bg. Read one product of the AutoPower.bg car parts store from its link (as Search AutoPower.bg car parts returns it): its name, part number, brand, price in euros with VAT, the price before a discount, the discount label and the saving when it is reduced, its gallery pictures, its rating and rating count when someone rated it, its EAN when shown, and its technical details as the description table lists them. The product page shows no stock line and no delivery line: those fields are null. A link to a product that no longer exists is refused.

- Site: autopower.bg
- Address: `reduck/autopower.bg/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autopower.bg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autopower.bg/get-product
```

## Input

- `url` (string, required): The link of the product page, as Search AutoPower.bg car parts or List AutoPower.bg deals returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `id` (string | null, optional)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `specs` (array, optional)
- `coupon` (string | null, optional): Null: the store shows no coupon or code on a product.
- `rating` (number | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `part_number` (string | null, optional)
- `saving_text` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `app_price_label` (string | null, optional): The page's own line on the prices of the store's mobile app, which it gives without an amount. Null when the page shows none.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get an AutoPower.bg car part" do?

Read one product of the AutoPower.bg car parts store from its link (as Search AutoPower.bg car parts returns it): its name, part number, brand, price in euros with VAT, the price before a discount, the discount label and the saving when it is reduced, its gallery pictures, its rating and rating count when someone rated it, its EAN when shown, and its technical details as the description table lists them. The product page shows no stock line and no delivery line: those fields are null. A link to a product that no longer exists is refused.

### How do I automatically get an AutoPower.bg car part on autopower.bg?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/get-product

### Is there a autopower.bg API to get an AutoPower.bg car part?

You do not need one. "Get an AutoPower.bg car part" drives the real autopower.bg pages in a browser, so it works whether or not autopower.bg offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, specs, coupon, images, rating, category, currency, delivery, ships_to, subtitle, condition, list_price, price_text, part_number, saving_text, availability, review_count, discount_label, shipping_price, app_price_label, list_price_text.

### Do I need to be logged in to autopower.bg?

No. It only uses pages of autopower.bg that are reachable without signing in.

### Does it change anything on autopower.bg, or only read data?

It only reads. It looks things up on autopower.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autopower.bg/get-product
