# Get an ASICS Singapore product

Automatically get an ASICS Singapore product on asics.com. Read one product of the ASICS Singapore store (asics.com/sg) from its URL or its style code (for example 1011C167-020, one colour of a model): name, price in Singapore dollars and the price before a discount, pictures, colour, each size with whether it is in stock, average rating and review count, and the store's delivery line. Fails with a not-found error when the store has no product with that code.

- Site: asics.com
- Address: `reduck/asics.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asics.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asics.com/get-product
```

## Input

- `id` (string, optional): The style code of one colour of the product, for example 1011C167-020 (search-products returns it as id).
- `url` (string, optional): The product's URL on asics.com/sg, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `colour` (string | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get an ASICS Singapore product" do?

Read one product of the ASICS Singapore store (asics.com/sg) from its URL or its style code (for example 1011C167-020, one colour of a model): name, price in Singapore dollars and the price before a discount, pictures, colour, each size with whether it is in stock, average rating and review count, and the store's delivery line. Fails with a not-found error when the store has no product with that code.

### How do I automatically get an ASICS Singapore product on asics.com?

Ask an AI agent connected to Reduck to run reduck/asics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/get-product

### Is there a asics.com API to get an ASICS Singapore product?

You do not need one. "Get an ASICS Singapore product" drives the real asics.com pages in a browser, so it works whether or not asics.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, sizes, colour, coupon, images, rating, currency, delivery, ships_to, condition, list_price, price_text, availability, review_count, shipping_price.

### Do I need to be logged in to asics.com?

No. It only uses pages of asics.com that are reachable without signing in.

### Does it change anything on asics.com, or only read data?

It only reads. It looks things up on asics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asics.com/get-product
