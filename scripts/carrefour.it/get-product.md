# Get Carrefour Italy product

Automatically get Carrefour Italy product on carrefour.it. Read one Carrefour.it (Italy) product page from its link or its product id, the barcode number that ends the link (as List Carrefour Italy deals returns them): id, link, name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date and any extra promotion, pictures, category path, dietary labels and the information sections of the page (ingredients and allergens, nutrition, storage, producer). Prices are those the online shop shows to a visitor who set no delivery address, so delivery, shipping_price and ships_to are null. availability is the page's out-of-stock line, else null: the page writes nothing for a product in stock. The page shows no rating or review. A product that does not exist fails with cause "not_found". Texts are in Italian.

- Site: carrefour.it
- Address: `reduck/carrefour.it/get-product`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product
```

## Input

- `id` (string, optional): The number that ends the product link, e.g. 8006680040048.
- `url` (string, optional): A carrefour.it product link, e.g. https://www.carrefour.it/p/delverde-no-4-spaghetti-500-g/8006680040048.html. Used when both are given.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the page shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows a delivery line only once an address is set.
- `ships_to` (string | null, required): Null: no address is set.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page's out-of-stock line. Null when it shows none.
- `review_count` (integer | null, required): Null: the page shows no review.
- `shipping_price` (number | null, required): Null: it depends on the basket and the address.
- `brand` (string | null, optional)
- `labels` (array, optional)
- `discount` (string | null, optional): As the page writes it, e.g. "28%".
- `categories` (array, optional)
- `deal_label` (string | null, optional): E.g. OFFERTA, or PAYBACK.
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `promotions` (array, optional): For example a lower price from a number of packs.
- `unit_price` (string | null, optional)
- `description` (string | null, optional): The page's sales denomination.
- `information` (array, optional)
- `deal_validity` (string | null, optional)

## FAQ

### What does "Get Carrefour Italy product" do?

Read one Carrefour.it (Italy) product page from its link or its product id, the barcode number that ends the link (as List Carrefour Italy deals returns them): id, link, name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date and any extra promotion, pictures, category path, dietary labels and the information sections of the page (ingredients and allergens, nutrition, storage, producer). Prices are those the online shop shows to a visitor who set no delivery address, so delivery, shipping_price and ships_to are null. availability is the page's out-of-stock line, else null: the page writes nothing for a product in stock. The page shows no rating or review. A product that does not exist fails with cause "not_found". Texts are in Italian.

### How do I automatically get Carrefour Italy product on carrefour.it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product

### Is there a carrefour.it API to get Carrefour Italy product?

You do not need one. "Get Carrefour Italy product" drives the real carrefour.it pages in a browser, so it works whether or not carrefour.it offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, labels, rating, currency, delivery, discount, ships_to, condition, categories, deal_label, list_price, promotions, unit_price, description, information, availability, review_count, deal_validity, shipping_price.

### Do I need to be logged in to carrefour.it?

No. It only uses pages of carrefour.it that are reachable without signing in.

### Does it change anything on carrefour.it, or only read data?

It only reads. It looks things up on carrefour.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.it/get-product
