# Get a Cielo furniture product

Automatically get a Cielo furniture product on cielo.co.za. Reads one product page of cielo.co.za, the South African furniture store, from its URL: name, price, price before a discount, stock line, delivery line, selected option (such as fabric or colour), SKU, short description and gallery pictures. Cielo shows no ratings or reviews. A link to a product that no longer exists fails with a not found error.

- Site: cielo.co.za
- Address: `reduck/cielo.co.za/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cielo.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/get-product
```

## Input

- `url` (string, required): A product link of cielo.co.za, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What to do to pay less than the price, in the page's words. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `summary` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `installment` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get a Cielo furniture product" do?

Reads one product page of cielo.co.za, the South African furniture store, from its URL: name, price, price before a discount, stock line, delivery line, selected option (such as fabric or colour), SKU, short description and gallery pictures. Cielo shows no ratings or reviews. A link to a product that no longer exists fails with a not found error.

### How do I automatically get a Cielo furniture product on cielo.co.za?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/get-product

### Is there a cielo.co.za API to get a Cielo furniture product?

You do not need one. "Get a Cielo furniture product" drives the real cielo.co.za pages in a browser, so it works whether or not cielo.co.za offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, price, coupon, images, rating, options, summary, currency, delivery, ships_to, condition, list_price, price_text, breadcrumbs, installment, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to cielo.co.za?

No. It only uses pages of cielo.co.za that are reachable without signing in.

### Does it change anything on cielo.co.za, or only read data?

It only reads. It looks things up on cielo.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cielo.co.za/get-product
