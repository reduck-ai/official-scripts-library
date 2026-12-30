# Get AUTODOC Germany product

Automatically get AUTODOC Germany product on autodoc.de. Read one product of autodoc.de (AUTODOC Germany) from its URL or article id: name, brand, article number, EAN, price in EUR, the recommended retail price (rrp) and discount when shown, the smallest quantity sold and its price, the refundable deposit (Pfand) that comes on top of the price, stock line, pictures, rating and review count, condition, seller, pack sizes, technical data, description, the reviews of the page and the compatible vehicles. price is for one piece: many parts are sold only in pairs or sets, see min_quantity. list_price is null when the shop strikes out no price: it compares with the recommended retail price. shipping_price is 0 when the page says delivery is free, else null, as the cost depends on the basket. Fails with a not_found error when the shop has no such product. The shop takes no postcode or country on its pages.

- Site: autodoc.de
- Address: `reduck/autodoc.de/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.de/get-product
```

## Input

- `id` (string, optional): The article id (the number at the end of the URL), e.g. 1165799. Used when url is not given.
- `url` (string, optional): A product URL as search-products returns it, e.g. https://www.autodoc.de/bosch/1165799.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `ean` (string | null, optional)
- `rrp` (number | null, optional)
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
- `rrp_text` (string | null, optional)
- `ships_to` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional)
- `price_unit` (string | null, optional)
- `rating_max` (number, optional)
- `description` (string | null, optional)
- `replacement` (object | null, optional)
- `availability` (string | null, optional)
- `deposit_text` (string | null, optional)
- `min_quantity` (integer | null, optional)
- `review_count` (integer | null, optional)
- `delivery_date` (string | null, optional)
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional)
- `characteristics` (array, optional)
- `min_quantity_price` (number | null, optional)
- `compatible_vehicles` (array, optional)
- `min_quantity_price_text` (string | null, optional)

## FAQ

### What does "Get AUTODOC Germany product" do?

Read one product of autodoc.de (AUTODOC Germany) from its URL or article id: name, brand, article number, EAN, price in EUR, the recommended retail price (rrp) and discount when shown, the smallest quantity sold and its price, the refundable deposit (Pfand) that comes on top of the price, stock line, pictures, rating and review count, condition, seller, pack sizes, technical data, description, the reviews of the page and the compatible vehicles. price is for one piece: many parts are sold only in pairs or sets, see min_quantity. list_price is null when the shop strikes out no price: it compares with the recommended retail price. shipping_price is 0 when the page says delivery is free, else null, as the cost depends on the basket. Fails with a not_found error when the shop has no such product. The shop takes no postcode or country on its pages.

### How do I automatically get AUTODOC Germany product on autodoc.de?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/get-product

### Is there a autodoc.de API to get AUTODOC Germany product?

You do not need one. "Get AUTODOC Germany product" drives the real autodoc.de pages in a browser, so it works whether or not autodoc.de offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, rrp, url, name, brand, price, sizes, coupon, images, rating, seller, deposit, reviews, category, currency, delivery, discount, rrp_text, ships_to, subtitle, condition, list_price, price_note, price_unit, rating_max, description, replacement, availability, deposit_text, min_quantity, review_count, delivery_date, article_number, shipping_price, characteristics, min_quantity_price, compatible_vehicles, min_quantity_price_text.

### Do I need to be logged in to autodoc.de?

No. It only uses pages of autodoc.de that are reachable without signing in.

### Does it change anything on autodoc.de, or only read data?

It only reads. It looks things up on autodoc.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.de/get-product
