# Get Deichmann product

Automatically get Deichmann product on deichmann.com. Read one product of the German Deichmann shop (deichmann.com/de-de) from its URL or its id: name (brand and model), price and the struck-through price before a sale with its discount badge and the 30-day lowest price, the D+ member code the page offers (in coupon), badges, colour and the other colours of the model, every size with whether it can be ordered, materials, article number, pictures, whether it is sold out, and the delivery line the page shows. The shop shows no rating, reviews or condition: those fields are null. Throws a not_found error for an id the shop does not have.

- Site: deichmann.com
- Address: `reduck/deichmann.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deichmann.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deichmann.com/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it, for example 190589. Give url or id.
- `url` (string, optional): The product's URL on deichmann.com/de-de, as search-products returns it, for example https://www.deichmann.com/de-de/p/s_oliver-sneaker-schwarz-190589.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): Brand and model, as the page writes them on two lines.
- `price` (number | null, required)
- `coupon` (string | null, required): The code the page offers D+ members, in its words, for example "Schon D+ Mitglied? Code kopieren & 20% sparen CC20Boots". Null when the page offers none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, for example "Kostenloser Versand ab 39 € & Rückversand".
- `ships_to` (string | null, required): Null: the shop names no place; its delivery is one promise for Germany.
- `condition` (string | null, required): Null: the shop sells new products only and states no condition.
- `availability` (string | null, required): The page shows no stock line before a size is chosen: its delivery line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): Null: delivery is free only from a basket of 39 €, a condition.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `sold_out` (boolean, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `display_name` (string | null, optional)
- `article_number` (string | null, optional)
- `discount_label` (string | null, optional)
- `inner_material` (array, optional)
- `outer_material` (array, optional)
- `list_price_text` (string | null, optional)
- `price_is_starting` (boolean, optional): True when the price is the lowest of several sizes.
- `lowest_30_day_price` (number | null, optional)

## FAQ

### What does "Get Deichmann product" do?

Read one product of the German Deichmann shop (deichmann.com/de-de) from its URL or its id: name (brand and model), price and the struck-through price before a sale with its discount badge and the 30-day lowest price, the D+ member code the page offers (in coupon), badges, colour and the other colours of the model, every size with whether it can be ordered, materials, article number, pictures, whether it is sold out, and the delivery line the page shows. The shop shows no rating, reviews or condition: those fields are null. Throws a not_found error for an id the shop does not have.

### How do I automatically get Deichmann product on deichmann.com?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/get-product

### Is there a deichmann.com API to get Deichmann product?

You do not need one. "Get Deichmann product" drives the real deichmann.com pages in a browser, so it works whether or not deichmann.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, currency, delivery, ships_to, sold_out, condition, list_price, price_text, availability, display_name, review_count, article_number, discount_label, inner_material, outer_material, shipping_price, list_price_text, price_is_starting, lowest_30_day_price.

### Do I need to be logged in to deichmann.com?

No. It only uses pages of deichmann.com that are reachable without signing in.

### Does it change anything on deichmann.com, or only read data?

It only reads. It looks things up on deichmann.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deichmann.com/get-product
