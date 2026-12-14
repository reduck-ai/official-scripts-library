# Add to Reliance Digital cart

Automatically add to Reliance Digital cart on reliancedigital.in. Add a product to the Reliance Digital cart of this browser and get the cart as it is after, with prices in rupees.

- Site: reliancedigital.in
- Address: `reduck/reliancedigital.in/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to fill a cart before you buy on the Indian store. Give the product's link or slug, and its size if it has several. It adds one unit; lines already in the cart stay. An unknown product or a size it does not have fails with an error. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reliancedigital.in/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/add_to_cart
```

## Input

- `product` (string, required): The product's slug (from Search Reliance Digital products) or a reliancedigital.in product link.
- `size` (string, optional): The size to add, one of the product's sizes (from Get Reliance Digital product). Needed only when it has several.

## Output

- `size` (string, required)
- `slug` (string, required)
- `count` (integer, required)
- `lines` (array, required)
- `item_id` (integer, required)
- `quantity_in_cart` (integer, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `delivery` (number | null, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Reliance Digital cart" do?

Add one unit of a Reliance Digital (reliancedigital.in, India) product to the shopping cart, by its slug or product link (and its size when it has several), and return the cart afterwards: each line with its item id, size, name, quantity, prices in rupees and a review_hash, plus the item count, subtotal, delivery and total. Works as a guest: lines already in the cart stay. Nothing is paid or ordered. An unknown product, a size it does not have, or one that cannot be bought fails with an error.

### How do I automatically add to Reliance Digital cart on reliancedigital.in?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/add_to_cart

### Is there a reliancedigital.in API to add to Reliance Digital cart?

You do not need one. "Add to Reliance Digital cart" drives the real reliancedigital.in pages in a browser, so it works whether or not reliancedigital.in offers an API for this.

### What information do I need to provide?

Required: product. Optional: size.

### What does it return?

It returns size, slug, count, lines, total, item_id, currency, delivery, subtotal, quantity_in_cart.

### Do I need to be logged in to reliancedigital.in?

No. It only uses pages of reliancedigital.in that are reachable without signing in.

### Does it change anything on reliancedigital.in, or only read data?

It makes changes on reliancedigital.in, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reliancedigital.in/add_to_cart
