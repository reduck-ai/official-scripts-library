# Get an Arcaplanet product

Automatically get an Arcaplanet product on arcaplanet.it. Read one product of arcaplanet.it, the Italian pet shop, from its page URL (as search-products gives it). Returns its id, name, brand, price, the struck best price of the last 30 days with its discount when the page shows one, the discount code the page shows with its condition, the recommended price, price per unit, pictures, the availability lines, the home delivery line with its dates, the selected variant and the other variants with their links and whether they can be bought, badges, loyalty points, the Trustpilot rating and review count, and the reviews the page shows. Delivery is to Italy only, with no place to choose, so ships_to is null. A link to a page that is not a product fails with an error that says where it led.

- Site: arcaplanet.it
- Address: `reduck/arcaplanet.it/get-product`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcaplanet.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/get-product
```

## Input

- `url` (string, required): The product page URL, e.g. https://www.arcaplanet.it/hills-science-plan-cane-adult-large-agnello-9616/p

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The discount code the page shows, with what it saves and its condition, in Italian. The price is without it. Null when the page shows none, or no price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line with its dates, in Italian. Null when the page shows none, as for a product out of stock.
- `ships_to` (null, required)
- `condition` (null, required)
- `availability` (string | null, required): The first availability line, in Italian (delivery).
- `review_count` (integer | null, required)
- `shipping_price` (null, required): The page shows no delivery price.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `ref_id` (string | null, optional)
- `reviews` (array, optional)
- `variant` (string | null, optional)
- `discount` (string | null, optional): As the page writes it, e.g. (-20%).
- `variants` (array, optional)
- `list_price` (number | null, optional): The struck best price of the last 30 days, null when the page shows none.
- `loyalty_points` (integer | null, optional)
- `price_per_unit` (string | null, optional)
- `recommended_price` (number | null, optional)
- `availability_lines` (array, optional)

## FAQ

### What does "Get an Arcaplanet product" do?

Read one product of arcaplanet.it, the Italian pet shop, from its page URL (as search-products gives it). Returns its id, name, brand, price, the struck best price of the last 30 days with its discount when the page shows one, the discount code the page shows with its condition, the recommended price, price per unit, pictures, the availability lines, the home delivery line with its dates, the selected variant and the other variants with their links and whether they can be bought, badges, loyalty points, the Trustpilot rating and review count, and the reviews the page shows. Delivery is to Italy only, with no place to choose, so ships_to is null. A link to a page that is not a product fails with an error that says where it led.

### How do I automatically get an Arcaplanet product on arcaplanet.it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/get-product

### Is there a arcaplanet.it API to get an Arcaplanet product?

You do not need one. "Get an Arcaplanet product" drives the real arcaplanet.it pages in a browser, so it works whether or not arcaplanet.it offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, ref_id, reviews, variant, currency, delivery, discount, ships_to, variants, condition, list_price, availability, review_count, loyalty_points, price_per_unit, shipping_price, recommended_price, availability_lines.

### Do I need to be logged in to arcaplanet.it?

No. It only uses pages of arcaplanet.it that are reachable without signing in.

### Does it change anything on arcaplanet.it, or only read data?

It only reads. It looks things up on arcaplanet.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcaplanet.it/get-product
