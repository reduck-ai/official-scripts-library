# Get EQ3 product

Automatically get EQ3 product on eq3.com. Read one product of the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars) from its URL or its handle (the handle search-products and list_deals give). Returns its name, price as the page shows it for the selected configuration, the struck-through price, the discount label and promotion name, the delivery line ("Receive between Feb 26 – Mar 26") and the stock and lead-time line ("In stock · delivered in 1–2 weeks", "Custom-made in Winnipeg · delivered in 10–14 weeks", or "Sold out"), breadcrumb, pictures, description, type, designer, tags, the option names and values, its variants (id, title, SKU, in stock), and its rating, review count, star breakdown and first reviews. A product that does not exist fails with cause "not_found".

- Site: eq3.com
- Address: `reduck/eq3.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eq3.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eq3.com/get-product
```

## Input

- `product` (string, required): The product's URL on eq3.com, or its handle, e.g. "salema-sofa-1".

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows for its selected configuration, the sale price when it shows one.
- `handle` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery date line of the page.
- `condition` (string | null, required): Null: EQ3 sells new products and the page states no condition.
- `availability` (string | null, required): The stock and lead-time line, or "Sold out".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `id` (integer | null, optional)
- `tags` (array, optional)
- `type` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `designer` (string | null, optional)
- `variants` (array, optional)
- `promotion` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `price_from` (boolean, optional): True when the page writes "from" before the price.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `rating_breakdown` (object | null, optional)

## FAQ

### What does "Get EQ3 product" do?

Read one product of the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars) from its URL or its handle (the handle search-products and list_deals give). Returns its name, price as the page shows it for the selected configuration, the struck-through price, the discount label and promotion name, the delivery line ("Receive between Feb 26 – Mar 26") and the stock and lead-time line ("In stock · delivered in 1–2 weeks", "Custom-made in Winnipeg · delivered in 10–14 weeks", or "Sold out"), breadcrumb, pictures, description, type, designer, tags, the option names and values, its variants (id, title, SKU, in stock), and its rating, review count, star breakdown and first reviews. A product that does not exist fails with cause "not_found".

### How do I automatically get EQ3 product on eq3.com?

Ask an AI agent connected to Reduck to run reduck/eq3.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/get-product

### Is there a eq3.com API to get EQ3 product?

You do not need one. "Get EQ3 product" drives the real eq3.com pages in a browser, so it works whether or not eq3.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, tags, type, price, handle, images, rating, options, reviews, currency, delivery, designer, variants, condition, promotion, breadcrumb, list_price, price_from, price_text, description, availability, review_count, discount_label, shipping_price, rating_breakdown.

### Do I need to be logged in to eq3.com?

No. It only uses pages of eq3.com that are reachable without signing in.

### Does it change anything on eq3.com, or only read data?

It only reads. It looks things up on eq3.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eq3.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eq3.com/get-product
