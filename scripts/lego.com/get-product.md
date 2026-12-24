# Get LEGO.com product

Automatically get LEGO.com product on lego.com. Read one product page of the official LEGO.com shop from its URL (as Search LEGO.com products returns it), in the US store or, with a country, in the store LEGO.com's location picker gives for that delivery destination (in English when that store offers it). Returns product code, SKU, name, theme, price and the struck-through price with the sale percentage and its note when on sale, currency, every picture of the gallery (main one first), availability text ("Available now", "Will ship by December 26, 2026", "Sold out"), the rating out of 5 and the review count the page shows, the delivery line of the page ("FREE Shipping with orders over $35!*"), the delivery destination the page names in ships_to ("United States"), badges (Exclusives, Retiring soon), age range, piece count, minifigure count, dimensions, headline, description, Insiders points and the order limit. shipping_price is null: the page gives delivery only under a condition. Reviews themselves are not included. A product link that LEGO.com no longer knows, also in the chosen country's store, fails with cause "not_found"; a country the picker does not offer fails with cause "unknown_country".

- Site: lego.com
- Address: `reduck/lego.com/get-product`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lego.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product
```

## Input

- `url` (string, required): The product's page on lego.com, e.g. https://www.lego.com/en-us/product/flower-arrangement-10345 (url of Search LEGO.com products).
- `country` (string, optional): A country code (NL) of LEGO.com's location picker: the product as the store that delivers there shows it, in its currency, in English when that store offers it. Without it, the store of the link.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The delivery destination the page's location button names, e.g. "United States".
- `condition` (string | null, required): Null: the page states no condition (LEGO sells new products).
- `availability` (string | null, required)
- `product_code` (string, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows delivery only under a condition (an order minimum).
- `sku` (string | null, optional)
- `theme` (string | null, optional)
- `badges` (array, optional)
- `headline` (string | null, optional)
- `age_range` (string | null, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional): The page's note on the struck-through price, e.g. "Before Nov 27 this item was offered at the strikethrough price".
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `piece_count` (integer | null, optional)
- `dimensions_cm` (object | null, optional)
- `insiders_points` (integer | null, optional)
- `sale_percentage` (integer | null, optional)
- `minifigure_count` (integer | null, optional)
- `max_order_quantity` (integer | null, optional)

## FAQ

### What does "Get LEGO.com product" do?

Read one product page of the official LEGO.com shop from its URL (as Search LEGO.com products returns it), in the US store or, with a country, in the store LEGO.com's location picker gives for that delivery destination (in English when that store offers it). Returns product code, SKU, name, theme, price and the struck-through price with the sale percentage and its note when on sale, currency, every picture of the gallery (main one first), availability text ("Available now", "Will ship by December 26, 2026", "Sold out"), the rating out of 5 and the review count the page shows, the delivery line of the page ("FREE Shipping with orders over $35!*"), the delivery destination the page names in ships_to ("United States"), badges (Exclusives, Retiring soon), age range, piece count, minifigure count, dimensions, headline, description, Insiders points and the order limit. shipping_price is null: the page gives delivery only under a condition. Reviews themselves are not included. A product link that LEGO.com no longer knows, also in the chosen country's store, fails with cause "not_found"; a country the picker does not offer fails with cause "unknown_country".

### How do I automatically get LEGO.com product on lego.com?

Ask an AI agent connected to Reduck to run reduck/lego.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product

### Is there a lego.com API to get LEGO.com product?

You do not need one. "Get LEGO.com product" drives the real lego.com pages in a browser, so it works whether or not lego.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns sku, url, name, price, theme, badges, images, rating, currency, delivery, headline, ships_to, age_range, condition, list_price, price_note, price_text, description, piece_count, availability, product_code, review_count, dimensions_cm, shipping_price, insiders_points, sale_percentage, minifigure_count, max_order_quantity.

### Do I need to be logged in to lego.com?

No. It only uses pages of lego.com that are reachable without signing in.

### Does it change anything on lego.com, or only read data?

It only reads. It looks things up on lego.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lego.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lego.com/get-product
