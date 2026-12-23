# Get Gaming.Gen.TR product

Automatically get Gaming.Gen.TR product on gaming.gen.tr. Read one product of Gaming.Gen.TR from its URL or its id: name, brand, model, categories, price in Turkish lira (and the struck-through price when the page shows one), pictures, rating, review count, the stock and dispatch lines of the page in its words, and the reviews the page shows. Delivery price and date are null: the page shows none. A product that does not exist fails with an error.

- Site: gaming.gen.tr
- Address: `reduck/gaming.gen.tr/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gaming.gen.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/get-product
```

## Input

- `id` (string, optional): The product's id (the number after /urun/ in its URL, the id of search-products). Used when url is not given.
- `url` (string, optional): The product's page, e.g. https://www.gaming.gen.tr/urun/736054/asus-dual-geforce-rtx-5070-oc-12gb-gddr7-192-bit-dlss-4-ekran-karti/

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line, else the first dispatch line, as the page writes it ("Pazartesi günü kargoda").
- `review_count` (number | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability_lines` (array, optional): Each line of the page's dispatch and stock panel ("Stoktan gönderim", "Mağazamızda stokta").

## FAQ

### What does "Get Gaming.Gen.TR product" do?

Read one product of Gaming.Gen.TR from its URL or its id: name, brand, model, categories, price in Turkish lira (and the struck-through price when the page shows one), pictures, rating, review count, the stock and dispatch lines of the page in its words, and the reviews the page shows. Delivery price and date are null: the page shows none. A product that does not exist fails with an error.

### How do I automatically get Gaming.Gen.TR product on gaming.gen.tr?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/get-product

### Is there a gaming.gen.tr API to get Gaming.Gen.TR product?

You do not need one. "Get Gaming.Gen.TR product" drives the real gaming.gen.tr pages in a browser, so it works whether or not gaming.gen.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, model, price, images, rating, reviews, currency, delivery, in_stock, condition, categories, list_price, price_text, availability, review_count, shipping_price, availability_lines.

### Do I need to be logged in to gaming.gen.tr?

No. It only uses pages of gaming.gen.tr that are reachable without signing in.

### Does it change anything on gaming.gen.tr, or only read data?

It only reads. It looks things up on gaming.gen.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gaming.gen.tr/get-product
