# Get AUTODOC Spain product

Automatically get AUTODOC Spain product on autodoc.es. Read one product of autodoc.es (AUTODOC Spain) from its URL or article id: name, brand, article number, EAN, price in EUR, recommended retail price and discount when shown, the refundable deposit that comes on top of the price, the smallest quantity sold, sizes, stock line, free delivery, pictures, rating and review count, condition, seller, characteristics, description, the reviews its page shows and the compatible vehicles. price is for one piece: some parts are sold only in pairs, see min_quantity, and set_price is the price of the quantity the shop preselects (2 brake discs, 4 tyres). Fails with a not_found error when the shop has no such product. Prices and delivery are for Spain.

- Site: autodoc.es
- Address: `reduck/autodoc.es/get-product`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.es/get-product
```

## Input

- `id` (string, optional): The article id (the number at the end of the URL), e.g. 707452. Used when url is not given.
- `url` (string, optional): A product URL as search-products returns it, e.g. https://www.autodoc.es/bosch/707452.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `deposit` (number | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `set_price` (number | null, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional)
- `price_unit` (string | null, optional)
- `rating_max` (number, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `deposit_text` (string | null, optional)
- `min_quantity` (integer | null, optional)
- `review_count` (integer | null, optional)
- `article_number` (string | null, optional)
- `can_be_ordered` (boolean, optional)
- `set_price_text` (string | null, optional)
- `shipping_price` (number | null, optional)
- `characteristics` (array, optional)
- `list_price_text` (string | null, optional)
- `compatible_vehicles` (array, optional)

## FAQ

### What does "Get AUTODOC Spain product" do?

Read one product of autodoc.es (AUTODOC Spain) from its URL or article id: name, brand, article number, EAN, price in EUR, recommended retail price and discount when shown, the refundable deposit that comes on top of the price, the smallest quantity sold, sizes, stock line, free delivery, pictures, rating and review count, condition, seller, characteristics, description, the reviews its page shows and the compatible vehicles. price is for one piece: some parts are sold only in pairs, see min_quantity, and set_price is the price of the quantity the shop preselects (2 brake discs, 4 tyres). Fails with a not_found error when the shop has no such product. Prices and delivery are for Spain.

### How do I automatically get AUTODOC Spain product on autodoc.es?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/get-product

### Is there a autodoc.es API to get AUTODOC Spain product?

You do not need one. "Get AUTODOC Spain product" drives the real autodoc.es pages in a browser, so it works whether or not autodoc.es offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, sizes, coupon, images, rating, seller, deposit, reviews, category, currency, delivery, discount, ships_to, subtitle, condition, set_price, list_price, price_note, price_unit, rating_max, description, availability, deposit_text, min_quantity, review_count, article_number, can_be_ordered, set_price_text, shipping_price, characteristics, list_price_text, compatible_vehicles.

### Do I need to be logged in to autodoc.es?

No. It only uses pages of autodoc.es that are reachable without signing in.

### Does it change anything on autodoc.es, or only read data?

It only reads. It looks things up on autodoc.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.es/get-product
