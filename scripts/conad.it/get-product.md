# Get a Conad product

Automatically get a Conad product on conad.it. Read one product of Conad's online shop (spesaonline.conad.it) from its URL or its id: name, brand, price, price before a discount, coupon (the lower price for holders of a Conad card), price per unit, quantity, pictures, offer dates, badges, category path, EAN, and the sections of its page (description, ingredients, nutrition, producer, storage). Prices, offers and stock depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), and ships_to names it. availability is the stock line when the page shows one, for example when the store does not sell the product (price is then null), else the store's first pickup time. Conad shows no ratings and no delivery price on its products, so these fields are null.

- Site: conad.it
- Address: `reduck/conad.it/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conad.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conad.it/get-product
```

## Input

- `id` (string, optional): Conad's product code, for example 10867371, as search-products returns it. Give url or id.
- `url` (string, optional): The product's page, for example https://spesaonline.conad.it/p/nutella-600-g--10867371. Give url or id.
- `zipCode` (string, optional): Italian postcode: price, offer and stock are those of the pickup store nearest to it. Default 20121 (Milano).

## Output

- `id` (string, required): Conad's product code.
- `ean` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay without a Conad card, in the chosen store. Null when the store does not sell the product.
- `badges` (array, required): The labels of the product, the extra points for holders of a Conad card included.
- `coupon` (string | null, required): The offer that lowers the price for holders of a Conad card: the shop's title of these offers, then the struck-through price and the price with the card, for example "Offerte con Carte Conad: 4,48€ 3,98€". Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the price is for pickup in the store.
- `quantity` (string | null, required)
- `sections` (array, required): The panels under the price, in page order.
- `ships_to` (string | null, required): The pickup store the page names, for which every field is shown.
- `condition` (string | null, required): Null: the shop states no condition.
- `breadcrumb` (array, required)
- `card_price` (number | null, required): The lower price shown for holders of a Conad card. Null when there is none.
- `list_price` (number | null, required): The struck-through price before the discount. Null when there is none.
- `price_note` (string | null, required)
- `unit_price` (string | null, required): The price per kg, litre or piece, as the page writes it.
- `offer_dates` (string | null, required): When the offer runs, as the page writes it.
- `availability` (string | null, required): The stock line of the product when the page shows one, else the store's first pickup time, in the page's words.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `discount_label` (string | null, required)
- `shipping_price` (number | null, required): Null: the price is for pickup in the store.
- `card_list_price` (number | null, required): The struck-through price beside card_price.

## FAQ

### What does "Get a Conad product" do?

Read one product of Conad's online shop (spesaonline.conad.it) from its URL or its id: name, brand, price, price before a discount, coupon (the lower price for holders of a Conad card), price per unit, quantity, pictures, offer dates, badges, category path, EAN, and the sections of its page (description, ingredients, nutrition, producer, storage). Prices, offers and stock depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), and ships_to names it. availability is the stock line when the page shows one, for example when the store does not sell the product (price is then null), else the store's first pickup time. Conad shows no ratings and no delivery price on its products, so these fields are null.

### How do I automatically get a Conad product on conad.it?

Ask an AI agent connected to Reduck to run reduck/conad.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/get-product

### Is there a conad.it API to get a Conad product?

You do not need one. "Get a Conad product" drives the real conad.it pages in a browser, so it works whether or not conad.it offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, rating, currency, delivery, quantity, sections, ships_to, condition, breadcrumb, card_price, list_price, price_note, unit_price, offer_dates, availability, review_count, discount_label, shipping_price, card_list_price.

### Do I need to be logged in to conad.it?

No. It only uses pages of conad.it that are reachable without signing in.

### Does it change anything on conad.it, or only read data?

It only reads. It looks things up on conad.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conad.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conad.it/get-product
