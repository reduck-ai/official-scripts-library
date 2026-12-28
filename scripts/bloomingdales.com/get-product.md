# Get Bloomingdale's product

Automatically get Bloomingdale's product on bloomingdales.com. Read one Bloomingdales.com product by id or link, for a US ZIP code you can give: name, brand, description, bullet points, the price and regular price in US dollars of the color and size the page opens on, the prices as Bloomingdale's writes them, percent off, when the sale ends, the coupon (an offer that lowers the price, such as a multi-buy or a rebate, with its conditions), every other offer (gifts, points, free delivery), rating, review count and rating distribution, the first reviews the page shows, the delivery line for that ZIP and the ZIP it ships to, the stock line, the standard shipping fee (null when shipping is free only with a minimum purchase), shipping notes, the most per order, every picture of its gallery, and every variant (UPC id and number, color, size, in stock, stock line, ship message, delivery line and arrival date, seller, price, coupon). Without a ZIP, the one the browser holds, else 10001. An id that Bloomingdale's does not know fails with a message that says so.

- Site: bloomingdales.com
- Address: `reduck/bloomingdales.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bloomingdales.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product
```

## Input

- `product` (string, required): A Bloomingdale's product id (e.g. "631292") or a product link with ?ID=, as returned by Search Bloomingdale's products.
- `zipCode` (string, optional): The US ZIP code to deliver to, e.g. "99501". Without it, the one the browser holds, else 10001.

## Output

- `id` (string, required)
- `url` (string, required): The product's page on bloomingdales.com.
- `name` (string | null, required)
- `price` (number | null, required): The price to pay in US dollars without the coupon: the one the page shows first, of the color and size it opens on (selected_color, selected_size). Each variant has its own in variants. Null when the page shows no price.
- `coupon` (string | null, required): What to do to pay less than price and what it saves, for the color and size the page opens on, in the page's words with its conditions, e.g. "Buy 2 or more for $99 each: Applied in bag". Several are separated by " | ". Null when the page shows none.
- `images` (array, required): Every picture of the product's gallery, main one first.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required): ISO 4217 code of the currency of price (USD).
- `delivery` (string | null, required): The delivery line of the color and size the page opens on, for the ZIP of ships_to, e.g. "Expected to arrive in 3–6 business days", "Available for scheduled delivery to 10001."; else its shipping line, e.g. "Usually leaves the facility within 2 business days.".
- `ships_to` (string | null, required): The US ZIP code the delivery lines are for, e.g. "10001". Null when Bloomingdale's gave no delivery answer for it.
- `variants` (array, required)
- `condition` (string | null, required): Null: Bloomingdale's states no condition on its products.
- `availability` (string | null, required): The stock line of the color and size the page opens on, e.g. "Low Stock", else the first line of its delivery, e.g. "In Stock", "Not available for shipping". Null when it states none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The standard shipping fee of the color and size the page opens on, in US dollars (0 when standard shipping is free). Null when it states none, or when shipping is free only with a minimum purchase (see shipping_notes).
- `brand` (string | null, optional)
- `badges` (array, optional): The titles of those offers, e.g. "Gift with purchase".
- `offers` (array, optional): Every offer the page's Details give for the color and size it opens on, those that do not lower the price too: gifts, Loyallist points, free delivery, another item at a reduced price.
- `bullets` (array, optional)
- `reviews` (array, optional): The reviews the page shows first, newest first.
- `discount` (string | null, optional): e.g. "(40% off)".
- `sale_ends` (string | null, optional): e.g. "Sale ends 12/24/26".
- `list_price` (number | null, optional): The regular or original price shown beside price, when it is above it.
- `price_text` (string | null, optional): The prices as Bloomingdale's writes them, e.g. "Reg. $69.00 Sale $41.40".
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional)
- `selected_size` (string | null, optional)
- `review_summary` (string | null, optional): The summary of the reviews the page shows.
- `selected_color` (string | null, optional)
- `shipping_notes` (array, optional): e.g. "These items qualify for Free Shipping with minimum purchase!".
- `rating_distribution` (array, optional)
- `recommended_percent` (number | null, optional)

## FAQ

### What does "Get Bloomingdale's product" do?

Read one Bloomingdales.com product by id or link, for a US ZIP code you can give: name, brand, description, bullet points, the price and regular price in US dollars of the color and size the page opens on, the prices as Bloomingdale's writes them, percent off, when the sale ends, the coupon (an offer that lowers the price, such as a multi-buy or a rebate, with its conditions), every other offer (gifts, points, free delivery), rating, review count and rating distribution, the first reviews the page shows, the delivery line for that ZIP and the ZIP it ships to, the stock line, the standard shipping fee (null when shipping is free only with a minimum purchase), shipping notes, the most per order, every picture of its gallery, and every variant (UPC id and number, color, size, in stock, stock line, ship message, delivery line and arrival date, seller, price, coupon). Without a ZIP, the one the browser holds, else 10001. An id that Bloomingdale's does not know fails with a message that says so.

### How do I automatically get Bloomingdale's product on bloomingdales.com?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product

### Is there a bloomingdales.com API to get Bloomingdale's product?

You do not need one. "Get Bloomingdale's product" drives the real bloomingdales.com pages in a browser, so it works whether or not bloomingdales.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, offers, rating, bullets, reviews, currency, delivery, discount, ships_to, variants, condition, sale_ends, list_price, price_text, description, availability, max_quantity, review_count, selected_size, review_summary, selected_color, shipping_notes, shipping_price, rating_distribution, recommended_percent.

### Do I need to be logged in to bloomingdales.com?

No. It only uses pages of bloomingdales.com that are reachable without signing in.

### Does it change anything on bloomingdales.com, or only read data?

It only reads. It looks things up on bloomingdales.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bloomingdales.com/get-product
