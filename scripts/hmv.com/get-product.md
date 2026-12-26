# Get hmv.com product

Automatically get hmv.com product on hmv.com. Read one product of hmv.com (HMV, UK: music, films, technology, books, merchandise) from its URL, as Search hmv.com products returns it. Returns its id, name, artist or author, price in pounds, the price before the discount and the badge when the page shows a reduction, pictures, availability and delivery lines, Click and Collect line, the countries it ships to, format and the other details (release date, category, barcode) and the description. hmv.com shows no rating or reviews, and its delivery is free only above a basket amount, so the delivery price is null. A link that opens no product page fails with cause "not_found".

- Site: hmv.com
- Address: `reduck/hmv.com/get-product`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.com/get-product
```

## Input

- `url` (string, required): A product page of hmv.com, such as https://hmv.com/store/music/vinyl/abbey-road-(1), or its path.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `badge` (string | null, optional)
- `price` (number | null, optional)
- `artist` (string | null, optional)
- `format` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `details` (object, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `countries_served` (string | null, optional)
- `click_and_collect` (string | null, optional)

## FAQ

### What does "Get hmv.com product" do?

Read one product of hmv.com (HMV, UK: music, films, technology, books, merchandise) from its URL, as Search hmv.com products returns it. Returns its id, name, artist or author, price in pounds, the price before the discount and the badge when the page shows a reduction, pictures, availability and delivery lines, Click and Collect line, the countries it ships to, format and the other details (release date, category, barcode) and the description. hmv.com shows no rating or reviews, and its delivery is free only above a basket amount, so the delivery price is null. A link that opens no product page fails with cause "not_found".

### How do I automatically get hmv.com product on hmv.com?

Ask an AI agent connected to Reduck to run reduck/hmv.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/get-product

### Is there a hmv.com API to get hmv.com product?

You do not need one. "Get hmv.com product" drives the real hmv.com pages in a browser, so it works whether or not hmv.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, price, artist, format, images, rating, details, currency, delivery, in_stock, ships_to, condition, list_price, price_text, description, availability, review_count, shipping_price, countries_served, click_and_collect.

### Do I need to be logged in to hmv.com?

No. It only uses pages of hmv.com that are reachable without signing in.

### Does it change anything on hmv.com, or only read data?

It only reads. It looks things up on hmv.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.com/get-product
