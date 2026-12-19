# Get Canadian Tire product

Automatically get Canadian Tire product on canadiantire.ca. Read one canadiantire.ca product from its URL or its product code (as Search Canadian Tire products gives it, for example 0548723P). Returns id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, currency (CAD), images, rating, review_count, availability (the stock line of the store nearest the browser, "5 In Stock" or "Only 5 left", else "In stock online"), store_quantity, the pickup, same-day delivery and ship-to-home options with whether each is available, description, feature_bullets, specifications, breadcrumb, badges, sku_number, part_number, warranty and the product's variants. A product that is gone fails with cause "not_found". When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

- Site: canadiantire.ca
- Address: `reduck/canadiantire.ca/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadiantire.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product
```

## Input

- `id` (string, optional): The product code, for example 0548723P. Give url or id.
- `url` (string, optional): The product page, https://www.canadiantire.ca/en/pdp/....html, as Search Canadian Tire products gives it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price shown, the lowest of a range when the variants differ.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows delivery options, not a delivery line; see ship_to_home and same_day_delivery.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (number | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price before the cart.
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
- `same_day_delivery` (object | null, optional)

## FAQ

### What does "Get Canadian Tire product" do?

Read one canadiantire.ca product from its URL or its product code (as Search Canadian Tire products gives it, for example 0548723P). Returns id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, currency (CAD), images, rating, review_count, availability (the stock line of the store nearest the browser, "5 In Stock" or "Only 5 left", else "In stock online"), store_quantity, the pickup, same-day delivery and ship-to-home options with whether each is available, description, feature_bullets, specifications, breadcrumb, badges, sku_number, part_number, warranty and the product's variants. A product that is gone fails with cause "not_found". When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

### How do I automatically get Canadian Tire product on canadiantire.ca?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product

### Is there a canadiantire.ca API to get Canadian Tire product?

You do not need one. "Get Canadian Tire product" drives the real canadiantire.ca pages in a browser, so it works whether or not canadiantire.ca offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, pickup, rating, currency, delivery, store_id, variants, warranty, condition, price_max, sale_ends, breadcrumb, list_price, sku_number, description, part_number, availability, review_count, ship_to_home, price_message, shipping_price, specifications, store_quantity, feature_bullets, same_day_delivery.

### Do I need to be logged in to canadiantire.ca?

No. It only uses pages of canadiantire.ca that are reachable without signing in.

### Does it change anything on canadiantire.ca, or only read data?

It only reads. It looks things up on canadiantire.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadiantire.ca/get-product
