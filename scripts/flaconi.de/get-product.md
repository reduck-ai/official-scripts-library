# Get flaconi.de product

Automatically get flaconi.de product on flaconi.de. Read one product page of the German beauty shop flaconi.de from its link: name, brand, price in euros, price per unit, lowest price of the last 30 days, stock line, delivery dates and shipping line, rating, review count, pictures, description, details (ingredients, use, maker), a few of its reviews, and every size or colour with its own price and stock. A link with a variant returns that variant; without one, the variant the shop selects. A sold-out variant has in_stock false and no stock or delivery line. The shop has no delivery place to choose: prices and delivery are for Germany. A link to a product that no longer exists is refused.

- Site: flaconi.de
- Address: `reduck/flaconi.de/get-product`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flaconi.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flaconi.de/get-product
```

## Input

- `url` (string, required): The product page, as Search flaconi.de products returns it, for example https://www.flaconi.de/haare/redken/volume-injection/redken-volume-injection-haarshampoo.html. It can name a variant: ?variant=<sku>.
- `variant` (string, optional): The sku of the size or colour to read, from variants or from a search result. It replaces the variant of the link.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery dates and the shipping line, as the page writes them.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the selected variant ("Auf Lager", "Noch 3 auf Lager"). Null when it is sold out: the page then draws no such line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says that shipping is free. Null when free shipping depends on the basket ("Kostenloser Versand ab 34,90 €") or the page shows no shipping line.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `details` (array, optional): The sections under the buy button, for example ingredients and use.
- `reviews` (array, optional): The few reviews that the page gives with the product, not all of review_count.
- `group_id` (string | null, optional): The shop's id of the product, all variants together.
- `in_stock` (boolean | null, optional): Whether the page lets a shopper buy the selected variant.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `delivery_date` (string | null, optional)
- `return_policy` (string | null, optional)
- `lowest_price_30_days` (number | null, optional): 30-Tage-Bestpreis. It can be below price. Null when the page shows none.

## FAQ

### What does "Get flaconi.de product" do?

Read one product page of the German beauty shop flaconi.de from its link: name, brand, price in euros, price per unit, lowest price of the last 30 days, stock line, delivery dates and shipping line, rating, review count, pictures, description, details (ingredients, use, maker), a few of its reviews, and every size or colour with its own price and stock. A link with a variant returns that variant; without one, the variant the shop selects. A sold-out variant has in_stock false and no stock or delivery line. The shop has no delivery place to choose: prices and delivery are for Germany. A link to a product that no longer exists is refused.

### How do I automatically get flaconi.de product on flaconi.de?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/get-product

### Is there a flaconi.de API to get flaconi.de product?

You do not need one. "Get flaconi.de product" drives the real flaconi.de pages in a browser, so it works whether or not flaconi.de offers an API for this.

### What information do I need to provide?

Required: url. Optional: variant.

### What does it return?

It returns sku, url, name, size, brand, color, price, images, rating, details, reviews, currency, delivery, group_id, in_stock, ships_to, variants, condition, breadcrumb, price_text, unit_price, description, availability, product_type, review_count, delivery_date, return_policy, shipping_price, lowest_price_30_days.

### Do I need to be logged in to flaconi.de?

No. It only uses pages of flaconi.de that are reachable without signing in.

### Does it change anything on flaconi.de, or only read data?

It only reads. It looks things up on flaconi.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flaconi.de/get-product
