# Get blinkit product

Automatically get blinkit product on blinkit.com. Read one product of blinkit.com (India) from its link or its id: name, brand, unit, price and MRP in rupees, discount, gallery pictures, stock, the delivery time blinkit shows, its pack sizes with their prices, its categories and the details its page lists (description, ingredients, shelf life…). Prices, stock and delivery time are those of the store that serves the pincode given, or blinkit's default area (in Gurugram) without one. A product out of stock has no price, as on its page. blinkit shows no ratings or reviews. A product that blinkit no longer has, or a pincode it does not find or deliver to, fails with a user error.

- Site: blinkit.com
- Address: `reduck/blinkit.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blinkit.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blinkit.com/get-product
```

## Input

- `url` (string, optional): The product's link, such as https://blinkit.com/prn/amul-salted-butter/prid/160, as search-products returns it.
- `zipCode` (string, optional): An Indian pincode (6 digits, such as 560001) to deliver to: price, stock and delivery time are then those of the store that serves it. Omit for blinkit's default area.
- `product_id` (string, optional): The product's id (the number after /prid/ in its link). Give this or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `unit` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Null when the product is out of stock: blinkit then shows no price.
- `coupon` (string | null, optional): Null: blinkit shows no coupon on its products.
- `images` (array, optional)
- `rating` (number | null, optional): Null: blinkit shows no ratings.
- `details` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery time blinkit shows for the place, such as Delivery in 8 minutes. Null when the product is out of stock.
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional): The delivery place blinkit's header names, such as Bengaluru, Karnataka 560001, India.
- `variants` (array, optional)
- `condition` (string | null, optional)
- `inventory` (integer | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional): Out of stock, or the delivery time of a product in stock.
- `review_count` (integer | null, optional): Null: blinkit shows no reviews.
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): Null: blinkit's delivery fee depends on the cart.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get blinkit product" do?

Read one product of blinkit.com (India) from its link or its id: name, brand, unit, price and MRP in rupees, discount, gallery pictures, stock, the delivery time blinkit shows, its pack sizes with their prices, its categories and the details its page lists (description, ingredients, shelf life…). Prices, stock and delivery time are those of the store that serves the pincode given, or blinkit's default area (in Gurugram) without one. A product out of stock has no price, as on its page. blinkit shows no ratings or reviews. A product that blinkit no longer has, or a pincode it does not find or deliver to, fails with a user error.

### How do I automatically get blinkit product on blinkit.com?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/get-product

### Is there a blinkit.com API to get blinkit product?

You do not need one. "Get blinkit product" drives the real blinkit.com pages in a browser, so it works whether or not blinkit.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns url, name, unit, brand, price, coupon, images, rating, details, currency, delivery, in_stock, ships_to, variants, condition, inventory, categories, list_price, price_note, price_text, product_id, availability, review_count, discount_label, shipping_price, list_price_text.

### Do I need to be logged in to blinkit.com?

No. It only uses pages of blinkit.com that are reachable without signing in.

### Does it change anything on blinkit.com, or only read data?

It only reads. It looks things up on blinkit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blinkit.com/get-product
