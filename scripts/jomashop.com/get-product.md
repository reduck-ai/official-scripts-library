# Get Jomashop product

Automatically get Jomashop product on jomashop.com. Read one Jomashop product page from its URL (as search-products returns it) or its URL key ("omega-watch-21230445203001"). Returns its name, brand, SKU, model, UPC, price (the bold price of the page: after coupon when the page shows a coupon, else the asking price), the asking price, the retail price, the discount label, the coupon amount and code, the sale label (for example "Holiday Sale"), stock status and availability line, condition, rating and review count, every picture, breadcrumb, description and the spec table grouped as the page groups it. Prices are in US dollars. A link to a product that no longer exists fails with an error.

- Site: jomashop.com
- Address: `reduck/jomashop.com/get-product`
- Updated: 2026-12-18 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jomashop.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jomashop.com/get-product
```

## Input

- `url` (string, required): The product page URL (https://www.jomashop.com/<key>.html), or its URL key.

## Output

- `sku` (string | null, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The bold price of the page: after coupon when the page shows a coupon, else the asking price.
- `images` (array, required)
- `rating` (number | null, required)
- `url_key` (string, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: this version does not read the delivery line.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page's free shipping applies under a condition (orders over $100, contiguous 48 states).
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `model_id` (string | null, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `sale_label` (string | null, optional)
- `coupon_code` (string | null, optional)
- `description` (string | null, optional)
- `stock_status` (string | null, optional)
- `coupon_amount` (number | null, optional)
- `shipping_note` (string | null, optional)
- `discount_label` (string | null, optional)
- `limited_quantity` (boolean | null, optional)
- `price_before_coupon` (number | null, optional): The asking price, when the page shows a coupon. Null otherwise.

## FAQ

### What does "Get Jomashop product" do?

Read one Jomashop product page from its URL (as search-products returns it) or its URL key ("omega-watch-21230445203001"). Returns its name, brand, SKU, model, UPC, price (the bold price of the page: after coupon when the page shows a coupon, else the asking price), the asking price, the retail price, the discount label, the coupon amount and code, the sale label (for example "Holiday Sale"), stock status and availability line, condition, rating and review count, every picture, breadcrumb, description and the spec table grouped as the page groups it. Prices are in US dollars. A link to a product that no longer exists fails with an error.

### How do I automatically get Jomashop product on jomashop.com?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/get-product

### Is there a jomashop.com API to get Jomashop product?

You do not need one. "Get Jomashop product" drives the real jomashop.com pages in a browser, so it works whether or not jomashop.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, upc, url, name, brand, price, images, rating, url_key, currency, delivery, model_id, condition, attributes, breadcrumb, list_price, sale_label, coupon_code, description, availability, review_count, stock_status, coupon_amount, shipping_note, discount_label, shipping_price, limited_quantity, price_before_coupon.

### Do I need to be logged in to jomashop.com?

No. It only uses pages of jomashop.com that are reachable without signing in.

### Does it change anything on jomashop.com, or only read data?

It only reads. It looks things up on jomashop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jomashop.com/get-product
