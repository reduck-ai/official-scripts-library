# Get Datart product

Automatically get Datart product on datart.cz. Read one product of datart.cz (Czech electronics shop) from its URL: name, code, EAN, brand, category, price and the struck-through price with its label (Datart shows the lowest price of the last 30 days), the saving, all gallery pictures, rating and review count, flags (free pickup, extended warranty), the e-shop stock line, the delivery date, the stock in Datart's stores, the price with a discount code when the page shows one, the description and the technical parameters. Prices are in Czech crowns (CZK). A link to a product that is gone fails with an error.

- Site: datart.cz
- Address: `reduck/datart.cz/get-product`
- Updated: 2026-12-21 (v2)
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
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: Datart names no place for its delivery line, which is one promise for Czechia.
- `condition` (string | null, required): The condition flag of a second-hand (bazar) item, as the page writes it ("Zánovní", "Rozbaleno"). Null for a new item.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the price of delivery shows only in the delivery options dialog.
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `flags` (array, optional)
- `category` (string | null, optional)
- `code_price` (number | null, optional)
- `list_price` (number | null, optional): The lowest price of the last 30 days, or for a second-hand item the price of the item new.
- `price_text` (string | null, optional)
- `properties` (array, optional)
- `description` (string | null, optional)
- `discount_text` (string | null, optional)
- `list_price_label` (string | null, optional): What the struck-through price is, in the site's words ("Nejnižší cena za posledních 30 dní.", or "Prodejní cena nového produktu." for a second-hand item).
- `store_availability` (string | null, optional)

## FAQ

### What does "Get Datart product" do?

Read one product of datart.cz (Czech electronics shop) from its URL: name, code, EAN, brand, category, price and the struck-through price with its label (Datart shows the lowest price of the last 30 days), the saving, all gallery pictures, rating and review count, flags (free pickup, extended warranty), the e-shop stock line, the delivery date, the stock in Datart's stores, the price with a discount code when the page shows one, the description and the technical parameters. Prices are in Czech crowns (CZK). A link to a product that is gone fails with an error.

### How do I automatically get Datart product on datart.cz?

Ask an AI agent connected to Reduck to run reduck/datart.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/get-product

### Is there a datart.cz API to get Datart product?

You do not need one. "Get Datart product" drives the real datart.cz pages in a browser, so it works whether or not datart.cz offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, gtin, name, brand, flags, price, images, rating, category, currency, delivery, ships_to, condition, code_price, list_price, price_text, properties, description, availability, review_count, discount_text, shipping_price, list_price_label, store_availability.

### Do I need to be logged in to datart.cz?

No. It only uses pages of datart.cz that are reachable without signing in.

### Does it change anything on datart.cz, or only read data?

It only reads. It looks things up on datart.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/datart.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/datart.cz/get-product
