# Get Datart product

Automatically get Datart product on datart.cz. Read one product of datart.cz (Czech electronics shop) from its URL: name, code, EAN, brand, category, price, the struck-through price with its label and the lowest price of the last 30 days, the saving, the discount code with the price it gives, the price with installation of a built-in appliance, all gallery pictures, rating, review count and the reviews on the page, variants, flags (free delivery, extended warranty), the condition of a second-hand item, the e-shop stock line, every way of delivery with its date and price, the stock in Datart's stores, the description and the technical parameters. Prices are in Czech crowns (CZK). A link to a product that is gone, or to a list of products, fails with an error.

- Site: datart.cz
- Address: `reduck/datart.cz/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/datart.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/datart.cz/get-product
```

## Input

- `url` (string, required): The product's page on datart.cz, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `code` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `flags` (array, optional)
- `price` (number | null, optional): The price without the coupon.
- `coupon` (string | null, optional): What lowers the price, as the page writes it: a discount code to enter in the cart, with the price it gives ("EXTRA CENA – Cena s kódem 3 599 Kč – BRAUNORALB40"), or the price of an appliance bought with its installation. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional): The reviews the page shows, 10 at most.
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first option of delivery to an address that Datart lists, with its date and price. Null when the item is only picked up in a store.
- `ships_to` (string | null, optional): Null: Datart names no place for its delivery line, which is one promise for Czechia.
- `variants` (array, optional): The other variants of the product (colour, size), each a product of its own.
- `condition` (string | null, optional): The condition flag of a second-hand (bazar) item, as the page writes it ("Zánovní", "Rozbaleno"). Null for a new item.
- `code_price` (number | null, optional)
- `list_price` (number | null, optional): The price before the discount that the page strikes through (the lowest of the last 30 days), or for a second-hand item the price of the item new.
- `price_text` (string | null, optional)
- `properties` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_text` (string | null, optional)
- `shipping_price` (number | null, optional): The price of the first option of delivery to an address. 0 when it is free. Null when Datart gives no exact price.
- `installed_price` (number | null, optional): The price of a built-in appliance bought together with its installation.
- `delivery_options` (array | null, optional): All the ways of delivery Datart lists, pickup points included. Empty when the item is only picked up in a store, null when Datart did not answer.
- `list_price_label` (string | null, optional): What the struck-through price is, in the site's words ("Nejnižší cena za posledních 30 dní.", or "Prodejní cena nového produktu." for a second-hand item).
- `lowest_price_30d` (number | null, optional): It can be below the price of today.
- `estimated_delivery` (string | null, optional): The date line beside the stock line ("u vás již 29. 12. 2026").
- `store_availability` (string | null, optional)
- `condition_description` (string | null, optional): What Datart says of the condition of a second-hand item.

## FAQ

### What does "Get Datart product" do?

Read one product of datart.cz (Czech electronics shop) from its URL: name, code, EAN, brand, category, price, the struck-through price with its label and the lowest price of the last 30 days, the saving, the discount code with the price it gives, the price with installation of a built-in appliance, all gallery pictures, rating, review count and the reviews on the page, variants, flags (free delivery, extended warranty), the condition of a second-hand item, the e-shop stock line, every way of delivery with its date and price, the stock in Datart's stores, the description and the technical parameters. Prices are in Czech crowns (CZK). A link to a product that is gone, or to a list of products, fails with an error.

### How do I automatically get Datart product on datart.cz?

Ask an AI agent connected to Reduck to run reduck/datart.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/get-product

### Is there a datart.cz API to get Datart product?

You do not need one. "Get Datart product" drives the real datart.cz pages in a browser, so it works whether or not datart.cz offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, code, gtin, name, brand, flags, price, coupon, images, rating, reviews, category, currency, delivery, ships_to, variants, condition, code_price, list_price, price_text, properties, description, availability, review_count, discount_text, shipping_price, installed_price, delivery_options, list_price_label, lowest_price_30d, estimated_delivery, store_availability, condition_description.

### Do I need to be logged in to datart.cz?

No. It only uses pages of datart.cz that are reachable without signing in.

### Does it change anything on datart.cz, or only read data?

It only reads. It looks things up on datart.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/datart.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/datart.cz/get-product
