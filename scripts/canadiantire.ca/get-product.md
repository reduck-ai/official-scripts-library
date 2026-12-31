# Get Canadian Tire product

Automatically get Canadian Tire product on canadiantire.ca. Read one canadiantire.ca product from its URL or its product code (as Search Canadian Tire products gives it, for example 0548723P), with an optional Canadian postal code (zipCode). Returns id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, coupon (a mail-in rebate or promo message with its condition), currency (CAD), images, rating, review_count, availability (the stock line of the store nearest the browser, "5 In Stock" or "Only 5 left", else "In stock online"), store_quantity, the pickup, same-day delivery and ship-to-home options with whether each is available, description, feature_bullets, specifications, breadcrumb, badges, sku_number, part_number, warranty and the product's variants. With zipCode, it also returns whether delivery reaches that postal code, the standard shipping and same-day delivery fees the page shows for it, shipping_price and ships_to (the postal code). A product that is gone fails with cause "not_found".

- Site: canadiantire.ca
- Address: `reduck/canadiantire.ca/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadiantire.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product
```

## Input

- `id` (string, optional): The product code, for example 0548723P. Give url or id.
- `url` (string, optional): The product page, https://www.canadiantire.ca/en/pdp/....html, as Search Canadian Tire products gives it.
- `zipCode` (string, optional): A Canadian postal code (M4C 1B5): the delivery eligibility and fees are read for it, as the page's postal code picker shows them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price shown, the lowest of a range when the variants differ.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the site's words: a mail-in rebate with its condition, or a promo message. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows delivery options, not a delivery line; see ship_to_home and same_day_delivery.
- `ships_to` (string | null, required): The postal code the delivery fees are for ("M4C 1B5"). Null without zipCode: the page names no delivery place.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (number | null, required)
- `shipping_price` (number | null, required): With zipCode, the same-day delivery fee when same-day delivery is offered there, else the standard shipping fee. Null without zipCode: the page shows no delivery price before a postal code.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (object | null, optional)
- `store_id` (string | null, optional)
- `variants` (array, optional)
- `warranty` (string | null, optional)
- `price_max` (number | null, optional)
- `sale_ends` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the sale.
- `sku_number` (string | null, optional)
- `description` (string | null, optional)
- `part_number` (string | null, optional)
- `ship_to_home` (object | null, optional)
- `price_message` (string | null, optional)
- `specifications` (object, optional)
- `store_quantity` (number | null, optional)
- `feature_bullets` (array, optional)
- `delivery_in_range` (boolean | null, optional): False when the page says the postal code is out of range for delivery. Null without zipCode.
- `same_day_delivery` (object | null, optional)
- `same_day_delivery_fee` (number | null, optional): Null when same-day delivery is not offered at that postal code, or without zipCode.
- `standard_shipping_fee` (number | null, optional): Null when the page shows it Not Available, or without zipCode.

## FAQ

### What does "Get Canadian Tire product" do?

Read one canadiantire.ca product from its URL or its product code (as Search Canadian Tire products gives it, for example 0548723P), with an optional Canadian postal code (zipCode). Returns id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, coupon (a mail-in rebate or promo message with its condition), currency (CAD), images, rating, review_count, availability (the stock line of the store nearest the browser, "5 In Stock" or "Only 5 left", else "In stock online"), store_quantity, the pickup, same-day delivery and ship-to-home options with whether each is available, description, feature_bullets, specifications, breadcrumb, badges, sku_number, part_number, warranty and the product's variants. With zipCode, it also returns whether delivery reaches that postal code, the standard shipping and same-day delivery fees the page shows for it, shipping_price and ships_to (the postal code). A product that is gone fails with cause "not_found".

### How do I automatically get Canadian Tire product on canadiantire.ca?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product

### Is there a canadiantire.ca API to get Canadian Tire product?

You do not need one. "Get Canadian Tire product" drives the real canadiantire.ca pages in a browser, so it works whether or not canadiantire.ca offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, pickup, rating, currency, delivery, ships_to, store_id, variants, warranty, condition, price_max, sale_ends, breadcrumb, list_price, sku_number, description, part_number, availability, review_count, ship_to_home, price_message, shipping_price, specifications, store_quantity, feature_bullets, delivery_in_range, same_day_delivery, same_day_delivery_fee, standard_shipping_fee.

### Do I need to be logged in to canadiantire.ca?

No. It only uses pages of canadiantire.ca that are reachable without signing in.

### Does it change anything on canadiantire.ca, or only read data?

It only reads. It looks things up on canadiantire.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadiantire.ca/get-product
