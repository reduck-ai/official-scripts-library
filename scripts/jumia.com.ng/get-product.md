# Get Jumia Nigeria product

Automatically get Jumia Nigeria product on jumia.com.ng. Fetch one Jumia Nigeria (jumia.com.ng) product page from its link, as Search Jumia Nigeria products gives it. Returns sku, id, url, name, brand, price and list price in naira (NGN) with the discount badge, images, availability, rating and rating count, seller, Jumia Express, campaign badge, coupon, categories, description and variants (each with its sku, name, price and stock line). availability is the page's stock line ("1 units left"), else the delivery line. delivery is the Door Delivery line of the page's default location, with its fee and date window, without the order countdown; shipping_price is that fee. shipping_from is the page's "+ shipping from" line, which can be a cheaper pickup station fee. A link that does not open a product page fails with an error that says so.

- Site: jumia.com.ng
- Address: `reduck/jumia.com.ng/get-product`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jumia.com.ng/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/get-product
```

## Input

- `url` (string, required): The product's link on jumia.com.ng (https://www.jumia.com.ng/<name>-<id>.html), as Search Jumia Nigeria products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (integer | null, optional)
- `sku` (string, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `jumia_express` (boolean, optional)
- `shipping_from` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Jumia Nigeria product" do?

Fetch one Jumia Nigeria (jumia.com.ng) product page from its link, as Search Jumia Nigeria products gives it. Returns sku, id, url, name, brand, price and list price in naira (NGN) with the discount badge, images, availability, rating and rating count, seller, Jumia Express, campaign badge, coupon, categories, description and variants (each with its sku, name, price and stock line). availability is the page's stock line ("1 units left"), else the delivery line. delivery is the Door Delivery line of the page's default location, with its fee and date window, without the order countdown; shipping_price is that fee. shipping_from is the page's "+ shipping from" line, which can be a cheaper pickup station fee. A link that does not open a product page fails with an error that says so.

### How do I automatically get Jumia Nigeria product on jumia.com.ng?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/get-product

### Is there a jumia.com.ng API to get Jumia Nigeria product?

You do not need one. "Get Jumia Nigeria product" drives the real jumia.com.ng pages in a browser, so it works whether or not jumia.com.ng offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, brand, price, coupon, images, rating, seller, currency, delivery, discount, in_stock, ships_to, variants, condition, categories, list_price, price_text, description, availability, review_count, jumia_express, shipping_from, shipping_price, list_price_text.

### Do I need to be logged in to jumia.com.ng?

No. It only uses pages of jumia.com.ng that are reachable without signing in.

### Does it change anything on jumia.com.ng, or only read data?

It only reads. It looks things up on jumia.com.ng and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jumia.com.ng/get-product
