# Get Carter-Cash product

Automatically get Carter-Cash product on carter-cash.com. Read one Carter-Cash (carter-cash.com, France) product page from its URL, as search-products returns it: name, reference (SKU), price in euros, pictures, brand, rating and review count, the reviews the page shows, its stock state, the pickup-in-store line and the delivery line with its date. A link to a product that no longer exists fails with cause "not_found". Run it from a French address.

- Site: carter-cash.com
- Address: `reduck/carter-cash.com/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carter-cash.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product
```

## Input

- `url` (string, required): The product page URL, as search-products returns it (https://www.carter-cash.com/pieces-auto/p/.../1000030319 or https://www.carter-cash.com/pneus/p/...).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line with its date, as the page writes it ("Disponible en livraison Dès le 23/12/2026").
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The first availability line of the page: its pickup-in-store line ("Retrait gratuit en magasin"), else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price before the cart.
- `id` (string, optional)
- `brand` (string | null, optional)
- `stock` (string | null, optional): The page's stock state from its own data, for example InStock or OutOfStock.
- `pickup` (string | null, optional)
- `reviews` (array, optional)
- `reference` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Carter-Cash product" do?

Read one Carter-Cash (carter-cash.com, France) product page from its URL, as search-products returns it: name, reference (SKU), price in euros, pictures, brand, rating and review count, the reviews the page shows, its stock state, the pickup-in-store line and the delivery line with its date. A link to a product that no longer exists fails with cause "not_found". Run it from a French address.

### How do I automatically get Carter-Cash product on carter-cash.com?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product

### Is there a carter-cash.com API to get Carter-Cash product?

You do not need one. "Get Carter-Cash product" drives the real carter-cash.com pages in a browser, so it works whether or not carter-cash.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, stock, images, pickup, rating, reviews, currency, delivery, condition, reference, description, availability, review_count, shipping_price.

### Do I need to be logged in to carter-cash.com?

No. It only uses pages of carter-cash.com that are reachable without signing in.

### Does it change anything on carter-cash.com, or only read data?

It only reads. It looks things up on carter-cash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carter-cash.com/get-product
