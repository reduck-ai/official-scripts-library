# Get Casio product (casio.com Portugal)

Automatically get Casio product (casio.com Portugal) on casio.com. Read one product of the official Casio online store of Portugal (casio.com/pt) from its page URL, as Search Casio products returns it: name, model code (SKU), series, pictures, price and price before a discount in euros, whether it is in stock online and its stock line, its delivery line, the store's labels (new, sold out, members only), its sizes and other models, its highlights and description, its average rating and review count, and the reviews the page shows first. A link that is not a product page, or a product the store no longer has, is refused. The store delivers in mainland Portugal only.

- Site: casio.com
- Address: `reduck/casio.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casio.com/get-product
```

## Input

- `url` (string, required): The product page on casio.com, such as https://www.casio.com/pt/watches/gshock/product.GW-M5610U-1/ (the url of a Search Casio products result).

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the page has no coupon line. A promotion the store puts on the product is in labels.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, with its condition. Null when the page shows none.
- `ships_to` (string | null, required): Null: the page names no place. The store delivers in mainland Portugal only.
- `condition` (string | null, required): Null: the store sells new items and states no condition.
- `availability` (string | null, required): The stock line of the page, such as "Esgotado online". Null when the page shows none, only the state of its button: see in_stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: delivery is free only for members or from a minimum basket, a condition. See delivery.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes the page offers, each with its own product page.
- `labels` (array, optional): In the store's words, such as "NOVIDADE", "Esgotado online" or "Só para membros da CASIO ID" (only CASIO ID members can buy it).
- `models` (array, optional): The models of the same design that the page offers, each with its own product page.
- `outlet` (boolean | null, optional)
- `series` (string | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `low_stock` (boolean | null, optional)
- `highlights` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Casio product (casio.com Portugal)" do?

Read one product of the official Casio online store of Portugal (casio.com/pt) from its page URL, as Search Casio products returns it: name, model code (SKU), series, pictures, price and price before a discount in euros, whether it is in stock online and its stock line, its delivery line, the store's labels (new, sold out, members only), its sizes and other models, its highlights and description, its average rating and review count, and the reviews the page shows first. A link that is not a product page, or a product the store no longer has, is refused. The store delivers in mainland Portugal only.

### How do I automatically get Casio product (casio.com Portugal) on casio.com?

Ask an AI agent connected to Reduck to run reduck/casio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casio.com/get-product

### Is there a casio.com API to get Casio product (casio.com Portugal)?

You do not need one. "Get Casio product (casio.com Portugal)" drives the real casio.com pages in a browser, so it works whether or not casio.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, sku, url, name, brand, price, sizes, coupon, images, labels, models, outlet, rating, series, reviews, category, currency, delivery, in_stock, ships_to, condition, low_stock, highlights, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to casio.com?

No. It only uses pages of casio.com that are reachable without signing in.

### Does it change anything on casio.com, or only read data?

It only reads. It looks things up on casio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casio.com/get-product
