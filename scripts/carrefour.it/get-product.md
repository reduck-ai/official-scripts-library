# Get Carrefour Italy product

Automatically get Carrefour Italy product on carrefour.it. Read one Carrefour.it (Italy) product page from its link or its product id, the barcode number that ends the link (as Search Carrefour Italy products returns them): id, link, name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date, coupon (a multi-buy or basket offer, with its condition), pictures, category path, dietary labels and the information sections of the page (ingredients and allergens, nutrition, storage, producer). zipCode, an Italian postcode (CAP), sets the place to deliver to: the price and stock are then those of the store that serves it, ships_to names it, delivery is the first delivery slot and delivery_costs the delivery cost by basket. Without it, the page is the one of a visitor who set no address: it names no place and no delivery. A product the store does not have has the page's line as availability, and a null price. A postcode the site does not know or does not deliver to is refused. The page shows no rating or review. A product that does not exist fails with cause "not_found". Texts are in Italian.

- Site: carrefour.it
- Address: `reduck/carrefour.it/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product
```

## Input

- `id` (string, optional): The number that ends the product link, e.g. 8006680040048.
- `url` (string, optional): A carrefour.it product link, e.g. https://www.carrefour.it/p/delverde-no-4-spaghetti-500-g/8006680040048.html. Used when both are given.
- `zipCode` (string, optional): An Italian postcode (CAP) to deliver to, e.g. 20132.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when the page shows none: the store does not have the product now.
- `coupon` (string | null, required): What to do to pay less than price, with its condition, e.g. a multi-buy offer. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the page shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery slot at the place of ships_to, in the site's words. Null without zipCode, or when the store does not have the product.
- `ships_to` (string | null, required): The place the site names, e.g. "Milano, 20132". Null without zipCode: the site names none.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The struck-through price. Null when the page shows none.
- `availability` (string | null, required): The page's out-of-stock line, else the first delivery slot when zipCode is given, else null: the page writes nothing.
- `review_count` (integer | null, required): Null: the page shows no review.
- `delivery_costs` (array, required): The delivery cost by basket, in the site's words. Empty without zipCode.
- `shipping_price` (number | null, required): Null: it depends on the basket, see delivery_costs.
- `brand` (string | null, optional)
- `labels` (array, optional)
- `discount` (string | null, optional): As the page writes it, e.g. "28%".
- `categories` (array, optional)
- `deal_label` (string | null, optional): E.g. OFFERTA, PAYBACK or PRENDI 2 PAGHI 1.
- `promotions` (array, optional): For example a lower price from a number of packs.
- `unit_price` (string | null, optional)
- `description` (string | null, optional): The page's sales denomination.
- `information` (array, optional)
- `deal_validity` (string | null, optional)

## FAQ

### What does "Get Carrefour Italy product" do?

Read one Carrefour.it (Italy) product page from its link or its product id, the barcode number that ends the link (as Search Carrefour Italy products returns them): id, link, name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date, coupon (a multi-buy or basket offer, with its condition), pictures, category path, dietary labels and the information sections of the page (ingredients and allergens, nutrition, storage, producer). zipCode, an Italian postcode (CAP), sets the place to deliver to: the price and stock are then those of the store that serves it, ships_to names it, delivery is the first delivery slot and delivery_costs the delivery cost by basket. Without it, the page is the one of a visitor who set no address: it names no place and no delivery. A product the store does not have has the page's line as availability, and a null price. A postcode the site does not know or does not deliver to is refused. The page shows no rating or review. A product that does not exist fails with cause "not_found". Texts are in Italian.

### How do I automatically get Carrefour Italy product on carrefour.it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product

### Is there a carrefour.it API to get Carrefour Italy product?

You do not need one. "Get Carrefour Italy product" drives the real carrefour.it pages in a browser, so it works whether or not carrefour.it offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, labels, rating, currency, delivery, discount, ships_to, condition, categories, deal_label, list_price, promotions, unit_price, description, information, availability, review_count, deal_validity, delivery_costs, shipping_price.

### Do I need to be logged in to carrefour.it?

No. It only uses pages of carrefour.it that are reachable without signing in.

### Does it change anything on carrefour.it, or only read data?

It only reads. It looks things up on carrefour.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.it/get-product
