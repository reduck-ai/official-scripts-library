# Get Albert Heijn Belgium (ah.be) product

Automatically get Albert Heijn Belgium (ah.be) product on ah.be. Read one product of the Belgian Albert Heijn webshop (ah.be) from its URL or its product number (1589 or wi1589): name, brand, EAN, price in euros, coupon, and when it is in the Bonus the struck-through price, the deal label (e.g. "VOOR 3.99"), its start and end dates and its period as the page says it ("vanaf maandag" when it has not started yet); pack size, normal price per unit, pictures, whether it can be ordered online and what the page says when it cannot, the short description and highlights, the variants (e.g. "los", "2 stuks") with their links, and the text of each information section of the page (description, ingredients, nutrition, storage...). price is what one costs; coupon is what the shopper must do to pay less, in the page's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. delivery is the free delivery offer of the product with its minimum ("gratis levering bij 15 euro"), null when it has none. A link that opens another product is refused with the product it opened; a product that is gone gives a not_found error. Prices are the national webshop prices: ah.be shows no rating or delivery price on a product page without a chosen delivery address, so those fields are null.

- Site: ah.be
- Address: `reduck/ah.be/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ah.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ah.be/get-product
```

## Input

- `id` (string, optional): The product number, as Search Albert Heijn Belgium products gives it (1589), or with its wi prefix.
- `url` (string, optional): The product's ah.be URL, e.g. https://www.ah.be/producten/product/wi1589/ah-smeuige-pindakaas.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one that the page shows, in euros. An offer on several is in coupon. When deal.period says the deal starts later, a reduced price holds from then.
- `coupon` (string | null, required): What the shopper must do to pay less than price, as the page's badge writes it: buy several ("2 voor 5.50", "1+1 gratis"), with its period when the page gives one ("1+2 gratis, vanaf 2 jan"). Null when there is none, or when the discount is already in price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): What the page says of the online order when the product cannot be ordered ("Niet bestelbaar"). Null when it can: the page then shows its stock only after a delivery slot is chosen.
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

### What does "Get Albert Heijn Belgium (ah.be) product" do?

Read one product of the Belgian Albert Heijn webshop (ah.be) from its URL or its product number (1589 or wi1589): name, brand, EAN, price in euros, coupon, and when it is in the Bonus the struck-through price, the deal label (e.g. "VOOR 3.99"), its start and end dates and its period as the page says it ("vanaf maandag" when it has not started yet); pack size, normal price per unit, pictures, whether it can be ordered online and what the page says when it cannot, the short description and highlights, the variants (e.g. "los", "2 stuks") with their links, and the text of each information section of the page (description, ingredients, nutrition, storage...). price is what one costs; coupon is what the shopper must do to pay less, in the page's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. delivery is the free delivery offer of the product with its minimum ("gratis levering bij 15 euro"), null when it has none. A link that opens another product is refused with the product it opened; a product that is gone gives a not_found error. Prices are the national webshop prices: ah.be shows no rating or delivery price on a product page without a chosen delivery address, so those fields are null.

### How do I automatically get Albert Heijn Belgium (ah.be) product on ah.be?

Ask an AI agent connected to Reduck to run reduck/ah.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/get-product

### Is there a ah.be API to get Albert Heijn Belgium (ah.be) product?

You do not need one. "Get Albert Heijn Belgium (ah.be) product" drives the real ah.be pages in a browser, so it works whether or not ah.be offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, deal, gtin, name, brand, price, coupon, images, rating, summary, currency, delivery, sections, ships_to, variants, condition, orderable, unit_size, highlights, list_price, unit_price, best_before, availability, review_count, shipping_price, unit_price_unit.

### Do I need to be logged in to ah.be?

No. It only uses pages of ah.be that are reachable without signing in.

### Does it change anything on ah.be, or only read data?

It only reads. It looks things up on ah.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ah.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ah.be/get-product
