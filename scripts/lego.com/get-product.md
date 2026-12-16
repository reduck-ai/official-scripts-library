# Get LEGO.com product

Automatically get LEGO.com product on lego.com. Read one product page of the official LEGO.com US shop from its URL (as Search LEGO.com products returns it). Returns product code, SKU, name, theme, price and the struck-through price with the sale percentage and its note when on sale, currency, every picture of the gallery (main one first), availability text ("Available now", "Will ship by December 26, 2026", "Temporarily out of stock"), the rating out of 5 and the review count the page shows, the delivery line of the page ("FREE Shipping with orders over $35!*"), badges (Exclusives, Retiring soon), age range, piece count, minifigure count, dimensions, headline, description, Insiders points and the order limit. shipping_price is null: the page gives delivery only under a condition. Reviews themselves are not included. A product link that LEGO.com no longer knows fails with cause "not_found". When LEGO.com refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: lego.com
- Address: `reduck/lego.com/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lego.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product
```

## Input

- `url` (string, required): The product's page on lego.com, e.g. https://www.lego.com/en-us/product/flower-arrangement-10345 (url of Search LEGO.com products).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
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

Read one product page of the official LEGO.com US shop from its URL (as Search LEGO.com products returns it). Returns product code, SKU, name, theme, price and the struck-through price with the sale percentage and its note when on sale, currency, every picture of the gallery (main one first), availability text ("Available now", "Will ship by December 26, 2026", "Temporarily out of stock"), the rating out of 5 and the review count the page shows, the delivery line of the page ("FREE Shipping with orders over $35!*"), badges (Exclusives, Retiring soon), age range, piece count, minifigure count, dimensions, headline, description, Insiders points and the order limit. shipping_price is null: the page gives delivery only under a condition. Reviews themselves are not included. A product link that LEGO.com no longer knows fails with cause "not_found". When LEGO.com refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get LEGO.com product on lego.com?

Ask an AI agent connected to Reduck to run reduck/lego.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product

### Is there a lego.com API to get LEGO.com product?

You do not need one. "Get LEGO.com product" drives the real lego.com pages in a browser, so it works whether or not lego.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, theme, badges, images, rating, currency, delivery, headline, age_range, condition, list_price, price_note, price_text, description, piece_count, availability, product_code, review_count, dimensions_cm, shipping_price, insiders_points, sale_percentage, minifigure_count, max_order_quantity.

### Do I need to be logged in to lego.com?

No. It only uses pages of lego.com that are reachable without signing in.

### Does it change anything on lego.com, or only read data?

It only reads. It looks things up on lego.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lego.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lego.com/get-product
