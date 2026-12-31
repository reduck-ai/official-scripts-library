# Get a Cecotec product (cecotec.es)

Automatically get a Cecotec product (cecotec.es) on cecotec.es. Reads one product of Cecotec's official Spanish store from its link or its id (category/slug, as search-products returns it): name, full title, category, EAN, price with VAT, the struck-through price and discount when the product is on offer, the offer's name and dates, pictures, stock line, delivery time line and free delivery line. Cecotec shows no ratings or reviews, so rating and review_count are null. The site has no postcode or country picker: every field is for delivery in Spain. A link that leads to no product fails with cause not_found.

- Site: cecotec.es
- Address: `reduck/cecotec.es/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cecotec.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cecotec.es/get-product
```

## Input

- `url` (string, required): The product's link on cecotec.es (https://cecotec.es/es/robots-aspiradores/conga-q200), or its id as search-products returns it (robots-aspiradores/conga-q200).

## Output

- `id` (string, required): category/slug, the id this script takes.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, VAT included.
- `coupon` (string | null, required): What the shopper must do to pay less than the price, in the page's words. Null: Cecotec's product page shows no coupon, a code is typed only in the cart.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery time line, as "Envío en 24-72 horas.".
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line, as "En Stock".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free.
- `ean` (string | null, optional)
- `badge` (string | null, optional): The name of the offer the product is in, as "OFERTA" or "Precio más bajo del año".
- `title` (string | null, optional): The long title the page shows under the name.
- `category` (string | null, optional)
- `discount` (string | null, optional): The discount the page shows next to the struck price, as "-4%".
- `in_stock` (boolean, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `offer_validity` (string | null, optional): The dates the page gives for the price.
- `delivery_cost_line` (string | null, optional): The free delivery line, as "¡Envío gratis para España!".

## FAQ

### What does "Get a Cecotec product (cecotec.es)" do?

Reads one product of Cecotec's official Spanish store from its link or its id (category/slug, as search-products returns it): name, full title, category, EAN, price with VAT, the struck-through price and discount when the product is on offer, the offer's name and dates, pictures, stock line, delivery time line and free delivery line. Cecotec shows no ratings or reviews, so rating and review_count are null. The site has no postcode or country picker: every field is for delivery in Spain. A link that leads to no product fails with cause not_found.

### How do I automatically get a Cecotec product (cecotec.es) on cecotec.es?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/get-product

### Is there a cecotec.es API to get a Cecotec product (cecotec.es)?

You do not need one. "Get a Cecotec product (cecotec.es)" drives the real cecotec.es pages in a browser, so it works whether or not cecotec.es offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, badge, price, title, coupon, images, rating, category, currency, delivery, discount, in_stock, ships_to, condition, list_price, price_text, description, availability, review_count, offer_validity, shipping_price, delivery_cost_line.

### Do I need to be logged in to cecotec.es?

No. It only uses pages of cecotec.es that are reachable without signing in.

### Does it change anything on cecotec.es, or only read data?

It only reads. It looks things up on cecotec.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cecotec.es/get-product
