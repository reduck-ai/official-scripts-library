# Get bonprix Austria product

Automatically get bonprix Austria product on bonprix.at. Read one product of bonprix Austria (bonprix.at: fashion, shoes, home) in one colour, from its link or its product number, as Search bonprix Austria products and List bonprix Austria deals return them. Returns name, brand, colour, price in euros, the price before a discount, the lowest price of the last 30 days when the shop gives it, discount, coupon, badges, pictures, delivery time, delivery price per order, rating, review count and the ten latest reviews, description, material and other details, category path, every colour with its own number, link and price, and every size with its link, price and stock line. coupon is what the shop offers on any order to pay less than price, with its condition, such as a discount for a newsletter sign-up. vouchers lists the shop's vouchers, those for free delivery included. Each colour is a product number of its own. Without a size, availability is the line that the page shows first; the link of a size, from sizes, reads that size. price_from is true when the price is that of the cheapest size. The shop has no setting for a delivery place, so ships_to is null. A product that the shop no longer has fails with cause not_found. Texts are in German.

- Site: bonprix.at
- Address: `reduck/bonprix.at/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.at/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.at/get-product
```

## Input

- `url` (string, optional): The product's link, such as https://www.bonprix.at/produkt/winterjacke-in-2-in1-optik-wollweiss-938675/. The link of a size, from sizes, selects that size. Give url or product_id.
- `product_id` (string, optional): The product number of one colour, such as 938675. Give url or product_id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `colors` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, with its condition, in the shop's words, such as "10% + Versand gratis – 30 Tage gültig nach Newsletter-Anmeldung, ab € 75 Warenwert". Several are separated by " | ", and only one can be used per order. price never includes it. Null when the shop shows none.
- `images` (array, required)
- `rating` (number | null, required): Out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the page states none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional): The latest reviews that the page holds, up to ten.
- `in_stock` (boolean, optional)
- `services` (array, optional)
- `vouchers` (array | null, optional): Every voucher of the shop's panel "Gutscheine & Rabatte", those for free delivery included. They are for the whole order, one per order. Null when the panel could not be read.
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price before the discount: crossed out, or marked "Früherer Preis". Null when there is none.
- `price_from` (boolean, optional): True when the page writes "ab": the price of the cheapest size.
- `description` (string | null, optional)
- `shipping_text` (string | null, optional): The delivery price in the page's words, such as "5,99 € pro Bestellung" (per order).
- `discount_percent` (number | null, optional)
- `short_description` (string | null, optional)
- `lowest_price_30_days` (number | null, optional): The "30-Tage Bestpreis", when the page gives it: the discount counts from it.

## FAQ

### What does "Get bonprix Austria product" do?

Read one product of bonprix Austria (bonprix.at: fashion, shoes, home) in one colour, from its link or its product number, as Search bonprix Austria products and List bonprix Austria deals return them. Returns name, brand, colour, price in euros, the price before a discount, the lowest price of the last 30 days when the shop gives it, discount, coupon, badges, pictures, delivery time, delivery price per order, rating, review count and the ten latest reviews, description, material and other details, category path, every colour with its own number, link and price, and every size with its link, price and stock line. coupon is what the shop offers on any order to pay less than price, with its condition, such as a discount for a newsletter sign-up. vouchers lists the shop's vouchers, those for free delivery included. Each colour is a product number of its own. Without a size, availability is the line that the page shows first; the link of a size, from sizes, reads that size. price_from is true when the price is that of the cheapest size. The shop has no setting for a delivery place, so ships_to is null. A product that the shop no longer has fails with cause not_found. Texts are in German.

### How do I automatically get bonprix Austria product on bonprix.at?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/get-product

### Is there a bonprix.at API to get bonprix Austria product?

You do not need one. "Get bonprix Austria product" drives the real bonprix.at pages in a browser, so it works whether or not bonprix.at offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, reviews, currency, delivery, in_stock, services, ships_to, vouchers, condition, attributes, breadcrumb, list_price, price_from, description, availability, review_count, shipping_text, shipping_price, discount_percent, short_description, lowest_price_30_days.

### Do I need to be logged in to bonprix.at?

No. It only uses pages of bonprix.at that are reachable without signing in.

### Does it change anything on bonprix.at, or only read data?

It only reads. It looks things up on bonprix.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.at/get-product
