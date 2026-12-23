# Get GameSwap product

Automatically get GameSwap product on gameswap.ca. Reads one product of GameSwap (gameswap.ca, Canada) from its link or its handle (the `id` of search-products): name, type, price in CAD of the condition the page selects (Loose, CIB, New...), price before a discount when shown, pictures, stock line ("Just 1 left. Order soon!"), shipping and store pickup lines, description, and every condition with its price and stock. GameSwap shows no ratings or reviews. A link to a product that no longer exists fails with cause "not_found".

- Site: gameswap.ca
- Address: `reduck/gameswap.ca/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gameswap.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/get-product
```

## Input

- `url` (string, required): https://www.gameswap.ca/products/<handle>, with ?variant=<id> to read one condition, or the handle alone (the `id` of search-products).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `tags` (array, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `pickup` (string | null, optional)
- `rating` (number | null, optional)
- `vendor` (string | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (integer, optional)
- `variant_id` (integer | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the page says shipping is calculated at checkout.

## FAQ

### What does "Get GameSwap product" do?

Reads one product of GameSwap (gameswap.ca, Canada) from its link or its handle (the `id` of search-products): name, type, price in CAD of the condition the page selects (Loose, CIB, New...), price before a discount when shown, pictures, stock line ("Just 1 left. Order soon!"), shipping and store pickup lines, description, and every condition with its price and stock. GameSwap shows no ratings or reviews. A link to a product that no longer exists fails with cause "not_found".

### How do I automatically get GameSwap product on gameswap.ca?

Ask an AI agent connected to Reduck to run reduck/gameswap.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/get-product

### Is there a gameswap.ca API to get GameSwap product?

You do not need one. "Get GameSwap product" drives the real gameswap.ca pages in a browser, so it works whether or not gameswap.ca offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, tags, price, images, pickup, rating, vendor, options, currency, delivery, variants, condition, list_price, price_text, product_id, variant_id, description, availability, product_type, review_count, shipping_price.

### Do I need to be logged in to gameswap.ca?

No. It only uses pages of gameswap.ca that are reachable without signing in.

### Does it change anything on gameswap.ca, or only read data?

It only reads. It looks things up on gameswap.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gameswap.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameswap.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gameswap.ca/get-product
