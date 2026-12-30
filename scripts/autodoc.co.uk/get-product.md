# Get AUTODOC UK product

Automatically get AUTODOC UK product on autodoc.co.uk. Read one product of autodoc.co.uk (AUTODOC UK) from its URL or article id: name, brand, article number, EAN, price in GBP, recommended retail price and discount when shown, core charge, unit price, sizes, stock line, delivery date, free shipping, pictures, rating and review count, condition, seller, specifications, advantages, description, the reviews its page shows and the compatible vehicles. Throws when the product does not exist. Prices and delivery are for Great Britain.

- Site: autodoc.co.uk
- Address: `reduck/autodoc.co.uk/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/get-product
```

## Input

- `id` (string, optional): The article id as search-products returns it, e.g. 7883369. Used when url is not given.
- `url` (string, optional): A product URL as search-products returns it, e.g. https://www.autodoc.co.uk/bosch/7883369.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `pack` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `set_price` (string | null, optional)
- `advantages` (string | null, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional)
- `rating_max` (number, optional)
- `tyre_label` (string | null, optional)
- `unit_price` (string | null, optional)
- `core_charge` (string | null, optional)
- `description` (string | null, optional)
- `safety_note` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `article_number` (string | null, optional)
- `can_be_ordered` (boolean, optional)
- `shipping_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `compatible_vehicles` (array, optional)

## FAQ

### What does "Get AUTODOC UK product" do?

Read one product of autodoc.co.uk (AUTODOC UK) from its URL or article id: name, brand, article number, EAN, price in GBP, recommended retail price and discount when shown, core charge, unit price, sizes, stock line, delivery date, free shipping, pictures, rating and review count, condition, seller, specifications, advantages, description, the reviews its page shows and the compatible vehicles. Throws when the product does not exist. Prices and delivery are for Great Britain.

### How do I automatically get AUTODOC UK product on autodoc.co.uk?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/get-product

### Is there a autodoc.co.uk API to get AUTODOC UK product?

You do not need one. "Get AUTODOC UK product" drives the real autodoc.co.uk pages in a browser, so it works whether or not autodoc.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, pack, brand, price, sizes, coupon, images, rating, seller, reviews, category, currency, delivery, discount, ships_to, subtitle, condition, set_price, advantages, list_price, price_note, rating_max, tyre_label, unit_price, core_charge, description, safety_note, availability, review_count, article_number, can_be_ordered, shipping_label, shipping_price, specifications, list_price_text, compatible_vehicles.

### Do I need to be logged in to autodoc.co.uk?

No. It only uses pages of autodoc.co.uk that are reachable without signing in.

### Does it change anything on autodoc.co.uk, or only read data?

It only reads. It looks things up on autodoc.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.co.uk/get-product
