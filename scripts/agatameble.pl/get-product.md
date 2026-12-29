# Get an Agata Meble product

Automatically get an Agata Meble product on agatameble.pl. One product of agatameble.pl (Agata, Polish furniture and home shop) from its page link: name, price in PLN, regular price, lowest price of the last 30 days, badges, pictures, shipping time, delivery options and their prices, rating and review count. Fails with a not-found error when the link leads to no product.

- Site: agatameble.pl
- Address: `reduck/agatameble.pl/get-product`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agatameble.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/get-product
```

## Input

- `url` (string, required): The link to the product's page on www.agatameble.pl, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `sku` (string, optional)
- `index` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `delivery_options` (array, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get an Agata Meble product" do?

One product of agatameble.pl (Agata, Polish furniture and home shop) from its page link: name, price in PLN, regular price, lowest price of the last 30 days, badges, pictures, shipping time, delivery options and their prices, rating and review count. Fails with a not-found error when the link leads to no product.

### How do I automatically get an Agata Meble product on agatameble.pl?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/get-product

### Is there a agatameble.pl API to get an Agata Meble product?

You do not need one. "Get an Agata Meble product" drives the real agatameble.pl pages in a browser, so it works whether or not agatameble.pl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, index, price, badges, coupon, images, rating, currency, delivery, in_stock, ships_to, condition, list_price, availability, review_count, shipping_price, delivery_options, lowest_price_30_days.

### Do I need to be logged in to agatameble.pl?

No. It only uses pages of agatameble.pl that are reachable without signing in.

### Does it change anything on agatameble.pl, or only read data?

It only reads. It looks things up on agatameble.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agatameble.pl/get-product
