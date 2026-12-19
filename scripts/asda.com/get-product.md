# Get ASDA Groceries product

Automatically get ASDA Groceries product on asda.com. Read one product of ASDA Groceries (asda.com/groceries) from its URL or its id: name, brand, price in pounds, price per unit, the price before a discount when the page shows one, the offer badge (for example "Any 2 for £4"), size, rating and review count, pictures, its category path, EAN and stock. ASDA shows no delivery line on a product: delivery is booked as a slot for the whole basket, so delivery and shipping_price are null. A product that ASDA no longer lists fails with an error. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: asda.com
- Address: `reduck/asda.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asda.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asda.com/get-product
```

## Input

- `id` (string, optional): The product's id, the last part of its URL (for example 489747). Used when url is not given.
- `url` (string, optional): The product's URL on asda.com, as search-products returns it (https://www.asda.com/groceries/product/<shelf>/<name>/<id>).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): Null: the page of a product that can be ordered shows no stock line. See in_stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `offer` (string | null, optional): The offer badge, for example Any 2 for £4. Null when none.
- `in_stock` (boolean | null, optional): Whether ASDA's data says the product can be ordered.
- `was_price` (number | null, optional): The struck-through price the page shows, null when none.
- `categories` (array, optional): The breadcrumb, from the top category to the shelf.
- `price_type` (string | null, optional): ASDA's kind of price: List, Rollback, Dropped...
- `max_quantity` (integer | null, optional)
- `price_per_unit` (string | null, optional): As the page writes it, for example £1.25/lt.

## FAQ

### What does "Get ASDA Groceries product" do?

Read one product of ASDA Groceries (asda.com/groceries) from its URL or its id: name, brand, price in pounds, price per unit, the price before a discount when the page shows one, the offer badge (for example "Any 2 for £4"), size, rating and review count, pictures, its category path, EAN and stock. ASDA shows no delivery line on a product: delivery is booked as a slot for the whole basket, so delivery and shipping_price are null. A product that ASDA no longer lists fails with an error. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get ASDA Groceries product on asda.com?

Ask an AI agent connected to Reduck to run reduck/asda.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/get-product

### Is there a asda.com API to get ASDA Groceries product?

You do not need one. "Get ASDA Groceries product" drives the real asda.com pages in a browser, so it works whether or not asda.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, size, brand, offer, price, images, rating, currency, delivery, in_stock, condition, was_price, categories, price_type, availability, max_quantity, review_count, price_per_unit, shipping_price.

### Do I need to be logged in to asda.com?

No. It only uses pages of asda.com that are reachable without signing in.

### Does it change anything on asda.com, or only read data?

It only reads. It looks things up on asda.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asda.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asda.com/get-product
