# Get Best Denki Singapore product

Automatically get Best Denki Singapore product on bestdenki.com.sg. Read one product of bestdenki.com.sg (Best Denki Singapore) from its URL: name, brand line, SKU, price and price before the discount in Singapore dollars, coupon (a cart discount or a code the page announces), offers and gifts, stock, delivery badge, pictures, overview and the specifications table. The page announces a cart discount without its amount: the cart shows it. delivery and shipping_price are set only when the page says delivery is free. The site shows no ratings or reviews, so those fields are null.

- Site: bestdenki.com.sg
- Address: `reduck/bestdenki.com.sg/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestdenki.com.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product
```

## Input

- `url` (string, required): A bestdenki.com.sg product page, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, for example "Extra Discount When Added To Cart!" or "Special Cart Price". The page does not say how much it saves: the cart does. Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's line on free delivery ("FREE DELIVERY AND INSTALLATION"). Null when it shows none, as on most products.
- `ships_to` (null, required): Null: the page names no delivery place; Best Denki delivers within Singapore only and has no place picker.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says delivery is free with no condition. Null otherwise: the page shows no delivery price.
- `sku` (string | null, optional)
- `stock` (string | null, optional)
- `labels` (array, optional): The offers and remarks that the page shows on the product, in its words: gifts, vouchers to redeem, cart discounts, extra charges.
- `overview` (string | null, optional)
- `full_name` (string | null, optional)
- `brand_line` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `delivery_badge` (string | null, optional): The delivery speed badge beside the stock ("Express Delivery", "Same Day Delivery"). Null when the page shows none.
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `climate_vouchers` (string | null, optional): The page's words when the product can be paid with Singapore's Climate Vouchers, a government scheme for households. Null when it cannot.

## FAQ

### What does "Get Best Denki Singapore product" do?

Read one product of bestdenki.com.sg (Best Denki Singapore) from its URL: name, brand line, SKU, price and price before the discount in Singapore dollars, coupon (a cart discount or a code the page announces), offers and gifts, stock, delivery badge, pictures, overview and the specifications table. The page announces a cart discount without its amount: the cart shows it. delivery and shipping_price are set only when the page says delivery is free. The site shows no ratings or reviews, so those fields are null.

### How do I automatically get Best Denki Singapore product on bestdenki.com.sg?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product

### Is there a bestdenki.com.sg API to get Best Denki Singapore product?

You do not need one. "Get Best Denki Singapore product" drives the real bestdenki.com.sg pages in a browser, so it works whether or not bestdenki.com.sg offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, stock, coupon, images, labels, rating, currency, delivery, overview, ships_to, condition, full_name, brand_line, list_price, price_text, product_id, availability, review_count, delivery_badge, shipping_price, specifications, list_price_text, climate_vouchers.

### Do I need to be logged in to bestdenki.com.sg?

No. It only uses pages of bestdenki.com.sg that are reachable without signing in.

### Does it change anything on bestdenki.com.sg, or only read data?

It only reads. It looks things up on bestdenki.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestdenki.com.sg/get-product
