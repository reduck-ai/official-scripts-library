# Get Liverpool product

Automatically get Liverpool product on liverpool.com.mx. Read one product of liverpool.com.mx from its URL or its product id: name, brand, price as the page shows it first (the lowest of a range when variants differ) and the highest, the price before the discount, currency (MXN), pictures, rating and review count, seller, delivery line, payment promotions, breadcrumbs, specifications, and every variant (color, size) with its own SKU, price, stock and pictures. A URL with a SKU (skuid) selects that variant. Give a Mexican postcode (zipCode) to get the delivery line for it; ships_to then names that postcode as the page does, and is null without one. A product id that does not exist fails with cause not_found.

- Site: liverpool.com.mx
- Address: `reduck/liverpool.com.mx/get-product`
- Updated: 2026-12-20 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/liverpool.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/liverpool.com.mx/get-product
```

## Input

- `url` (string, optional): The product's page URL, as search-products returns it (https://www.liverpool.com.mx/tienda/pdp/<name>/<id>?skuid=<sku>).
- `sku_id` (string, optional): A variant to select, by its SKU id (from variants).
- `zipCode` (string, optional): A Mexican postcode (5 digits) to deliver to: the delivery line and ships_to are then for that postcode.
- `product_id` (string, optional): The product id, when no URL is given.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price the page shows, in MXN: the lowest of its range when variants have different prices.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, in its words: for the postcode when one is given ("Recibe mañana · Comprando antes de las 7 pm").
- `ships_to` (string | null, required): The place the page names for its delivery ("C.P. 06600"). Null when no postcode is given: the page then names none.
- `variants` (array, required)
- `condition` (string | null, required): Always null: the page states no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The delivery line the page shows when the product can be ordered; null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free; null otherwise.
- `brand` (string | null, optional)
- `seller` (string | null, optional): The marketplace seller the page names. Null on Liverpool's own products, where the page names none.
- `sku_id` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `price_max` (number | null, optional): The highest price of the range, when the page shows a range.
- `list_price` (number | null, optional): The struck price before the discount (lowest of its range). Null when none.
- `promotions` (array, optional): The payment promotions of the selected variant, as the site words them ("Hasta 16 MSI").
- `breadcrumbs` (array, optional)
- `marketplace` (boolean, optional)
- `list_price_max` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Liverpool product" do?

Read one product of liverpool.com.mx from its URL or its product id: name, brand, price as the page shows it first (the lowest of a range when variants differ) and the highest, the price before the discount, currency (MXN), pictures, rating and review count, seller, delivery line, payment promotions, breadcrumbs, specifications, and every variant (color, size) with its own SKU, price, stock and pictures. A URL with a SKU (skuid) selects that variant. Give a Mexican postcode (zipCode) to get the delivery line for it; ships_to then names that postcode as the page does, and is null without one. A product id that does not exist fails with cause not_found.

### How do I automatically get Liverpool product on liverpool.com.mx?

Ask an AI agent connected to Reduck to run reduck/liverpool.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liverpool.com.mx/get-product

### Is there a liverpool.com.mx API to get Liverpool product?

You do not need one. "Get Liverpool product" drives the real liverpool.com.mx pages in a browser, so it works whether or not liverpool.com.mx offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, zipCode, product_id.

### What does it return?

It returns url, name, brand, price, images, rating, seller, sku_id, currency, delivery, in_stock, ships_to, variants, condition, price_max, list_price, product_id, promotions, breadcrumbs, marketplace, availability, review_count, list_price_max, shipping_price, specifications.

### Do I need to be logged in to liverpool.com.mx?

No. It only uses pages of liverpool.com.mx that are reachable without signing in.

### Does it change anything on liverpool.com.mx, or only read data?

It only reads. It looks things up on liverpool.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/liverpool.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liverpool.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/liverpool.com.mx/get-product
