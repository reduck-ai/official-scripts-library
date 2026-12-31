# Get Carrefour UAE product

Automatically get Carrefour UAE product on carrefouruae.com. Read one Carrefour UAE (carrefouruae.com) product page from its link or its product id (as Search Carrefour UAE products returns them): name, brand, price in dirhams with the struck-through price, coupon (a voucher code, the price for SHARE members, an offer on several items), discount and unit price, availability (the page's stock line, else its delivery line), delivery line and options, the delivery place, shipping price (0 when the page says free delivery), rating, review count, rating breakdown and the reviews the page shows, badges, seller and the other sellers' offers, variants (size, colour, capacity) with their product ids, highlights, description, specifications, quick-glance facts, warranty, barcode, minimum and maximum quantity, breadcrumb and images. A product out of stock has no price. Prices and delivery are for the store's default Dubai location, which ships_to names. An unknown product id fails with an error that says so.

- Site: carrefouruae.com
- Address: `reduck/carrefouruae.com/get-product`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefouruae.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/get-product
```

## Input

- `id` (string, optional): The product id, e.g. 1902801. Used when no url is given.
- `url` (string, optional): The product page link, e.g. https://www.carrefouruae.com/mafuae/en/full-fat-milk/crf-fresh-milk-ff-2l/p/1902801.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): How to pay less than price, as the page says: a voucher code, a price for SHARE members, an offer on several items.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `barcode` (string | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional): The delivery place the page names. Price, stock and delivery are for it.
- `variants` (array, optional)
- `vat_text` (string | null, optional)
- `warranty` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `highlights` (string | null, optional)
- `list_price` (number | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `max_quantity` (number | null, optional)
- `min_quantity` (number | null, optional)
- `other_offers` (array, optional)
- `quick_glance` (array, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `rating_breakdown` (array, optional)
- `other_offers_label` (string | null, optional)

## FAQ

### What does "Get Carrefour UAE product" do?

Read one Carrefour UAE (carrefouruae.com) product page from its link or its product id (as Search Carrefour UAE products returns them): name, brand, price in dirhams with the struck-through price, coupon (a voucher code, the price for SHARE members, an offer on several items), discount and unit price, availability (the page's stock line, else its delivery line), delivery line and options, the delivery place, shipping price (0 when the page says free delivery), rating, review count, rating breakdown and the reviews the page shows, badges, seller and the other sellers' offers, variants (size, colour, capacity) with their product ids, highlights, description, specifications, quick-glance facts, warranty, barcode, minimum and maximum quantity, breadcrumb and images. A product out of stock has no price. Prices and delivery are for the store's default Dubai location, which ships_to names. An unknown product id fails with an error that says so.

### How do I automatically get Carrefour UAE product on carrefouruae.com?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/get-product

### Is there a carrefouruae.com API to get Carrefour UAE product?

You do not need one. "Get Carrefour UAE product" drives the real carrefouruae.com pages in a browser, so it works whether or not carrefouruae.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, seller, barcode, reviews, currency, delivery, discount, ships_to, variants, vat_text, warranty, condition, breadcrumb, highlights, list_price, unit_price, description, availability, max_quantity, min_quantity, other_offers, quick_glance, review_count, shipping_price, specifications, delivery_options, rating_breakdown, other_offers_label.

### Do I need to be logged in to carrefouruae.com?

No. It only uses pages of carrefouruae.com that are reachable without signing in.

### Does it change anything on carrefouruae.com, or only read data?

It only reads. It looks things up on carrefouruae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefouruae.com/get-product
