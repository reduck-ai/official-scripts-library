# Get Bic Camera product

Automatically get Bic Camera product on biccamera.com. Read one product of biccamera.com (ビックカメラ.com) from its URL or its item id: name, brand, price in yen, coupon or subscription saving, campaigns, points, pictures, stock, delivery line and cost for a postcode, rating, review count, the reviews shown on the page and the variants (colour, capacity, size) with their price and stock. A product no longer sold keeps its last price, with the site's end-of-sale line as availability.

- Site: biccamera.com
- Address: `reduck/biccamera.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biccamera.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product
```

## Input

- `id` (string, optional): The item id, the number in /bc/item/<id>/ (also id in search-products).
- `url` (string, optional): The product page, e.g. https://www.biccamera.com/bc/item/14459233/
- `zipCode` (string, optional): Japanese postcode the delivery line is for, e.g. 530-0001. Omit for the site's default place (Toshima, Tokyo).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price with tax, in yen, before any coupon.
- `coupon` (string | null, optional): The coupon or subscription saving the page offers, with its condition, in the site's words.
- `images` (array, optional)
- `points` (string | null, optional): The Bic points line as the page writes it.
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line, without its order countdown.
- `ships_to` (string | null, optional): The place the page names for its delivery line.
- `variants` (array, optional)
- `campaigns` (array, optional): The product's other campaigns: trade-in, bonus points, bought together, instalments.
- `condition` (string | null, optional): Outlet or used mark in the product's name.
- `deal_label` (string | null, optional): The mark beside a reduced price, in the site's words.
- `list_price` (number | null, optional): The price struck through beside the price. Null: the site strikes none, a reduced price has only its deal label.
- `price_text` (string | null, optional)
- `availability` (string | null, optional): The stock line of the selected variant, else the page's stock or delivery line without its shipping cost.
- `review_count` (integer | null, optional)
- `price_comment` (string | null, optional): The sale line above the price.
- `shipping_price` (number | null, optional): In yen. 0 when the page says delivery is free. Null when it gives no cost.

## FAQ

### What does "Get Bic Camera product" do?

Read one product of biccamera.com (ビックカメラ.com) from its URL or its item id: name, brand, price in yen, coupon or subscription saving, campaigns, points, pictures, stock, delivery line and cost for a postcode, rating, review count, the reviews shown on the page and the variants (colour, capacity, size) with their price and stock. A product no longer sold keeps its last price, with the site's end-of-sale line as availability.

### How do I automatically get Bic Camera product on biccamera.com?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product

### Is there a biccamera.com API to get Bic Camera product?

You do not need one. "Get Bic Camera product" drives the real biccamera.com pages in a browser, so it works whether or not biccamera.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, points, rating, reviews, currency, delivery, ships_to, variants, campaigns, condition, deal_label, list_price, price_text, availability, review_count, price_comment, shipping_price.

### Do I need to be logged in to biccamera.com?

No. It only uses pages of biccamera.com that are reachable without signing in.

### Does it change anything on biccamera.com, or only read data?

It only reads. It looks things up on biccamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biccamera.com/get-product
