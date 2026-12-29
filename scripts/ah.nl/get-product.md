# Get Albert Heijn (ah.nl) product

Automatically get Albert Heijn (ah.nl) product on ah.nl. Read one product of the Albert Heijn webshop (ah.nl) from its URL or its product number (441199 or wi441199): name, brand, EAN, price in euros, coupon, and when it is in the Bonus the struck-through price, the deal label (e.g. "VOOR 1.49") and its start and end dates; pack size, price per unit, pictures, whether it can be ordered online and its stock label, the short description and highlights, the variants (e.g. "los", "2 stuks") with their links, the best-before promise after delivery, and the text of each information section of the page (description, ingredients, nutrition, storage...). price is what one costs; coupon is what the shopper must do to pay less, in the page's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. A link that opens another product is refused with the product it opened; a product that is gone gives a not_found error. Prices are the national webshop prices: ah.nl shows no rating, delivery price or delivery line on a product page without a chosen delivery address, so those fields are null.

- Site: ah.nl
- Address: `reduck/ah.nl/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ah.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ah.nl/get-product
```

## Input

- `id` (string, optional): The product number, as Search Albert Heijn products gives it (441199), or with its wi prefix.
- `url` (string, optional): The product's ah.nl URL, e.g. https://www.ah.nl/producten/product/wi441199/campina-halfvolle-melk-voordeelverpakking.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one, in euros, with a Bonus discount that needs nothing from the shopper already in it. An offer on several is in coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, as the page's badge writes it: buy several ("2 voor 5.50", "2e halve prijs", "1+1 gratis"). Null when there is none, or when the discount is already in price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock label the page shows (e.g. sold out), null when it shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `deal` (object | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `summary` (string | null, optional)
- `sections` (array, optional)
- `variants` (array, optional)
- `orderable` (boolean | null, optional)
- `unit_size` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `unit_price` (number | null, optional)
- `best_before` (string | null, optional)
- `unit_price_unit` (string | null, optional): e.g. KG, LT.

## FAQ

### What does "Get Albert Heijn (ah.nl) product" do?

Read one product of the Albert Heijn webshop (ah.nl) from its URL or its product number (441199 or wi441199): name, brand, EAN, price in euros, coupon, and when it is in the Bonus the struck-through price, the deal label (e.g. "VOOR 1.49") and its start and end dates; pack size, price per unit, pictures, whether it can be ordered online and its stock label, the short description and highlights, the variants (e.g. "los", "2 stuks") with their links, the best-before promise after delivery, and the text of each information section of the page (description, ingredients, nutrition, storage...). price is what one costs; coupon is what the shopper must do to pay less, in the page's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. A link that opens another product is refused with the product it opened; a product that is gone gives a not_found error. Prices are the national webshop prices: ah.nl shows no rating, delivery price or delivery line on a product page without a chosen delivery address, so those fields are null.

### How do I automatically get Albert Heijn (ah.nl) product on ah.nl?

Ask an AI agent connected to Reduck to run reduck/ah.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.nl/get-product

### Is there a ah.nl API to get Albert Heijn (ah.nl) product?

You do not need one. "Get Albert Heijn (ah.nl) product" drives the real ah.nl pages in a browser, so it works whether or not ah.nl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, deal, gtin, name, brand, price, coupon, images, rating, summary, currency, delivery, sections, ships_to, variants, condition, orderable, unit_size, highlights, list_price, unit_price, best_before, availability, review_count, shipping_price, unit_price_unit.

### Do I need to be logged in to ah.nl?

No. It only uses pages of ah.nl that are reachable without signing in.

### Does it change anything on ah.nl, or only read data?

It only reads. It looks things up on ah.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ah.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ah.nl/get-product
