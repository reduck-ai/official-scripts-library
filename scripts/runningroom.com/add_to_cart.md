# Add to Running Room cart

Automatically add to Running Room cart on runningroom.com. Add one unit of a Running Room Canada product to the cart and get the updated cart back.

- Site: runningroom.com
- Address: `reduck/runningroom.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the product's key or link and, for a product with options, the SKU of one variant from Get Running Room product. It returns each cart line with its options, quantity and prices in Canadian dollars, plus the item count and subtotal. Items already in the cart stay. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/runningroom.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/runningroom.com/add_to_cart
```

## Input

- `product` (string, required): The product's key (from Search Running Room products) or a ca.shop.runningroom.com product link.
- `variant_sku` (string, optional): The SKU of one variant (colour and size) from Get Running Room product. Needed when the product has options.

## Output

- `sku` (string, required)
- `count` (integer, required)
- `lines` (array, required)
- `quantity_in_cart` (integer, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Running Room cart" do?

Add one unit of a Running Room Canada (ca.shop.runningroom.com) product to the shopping cart, as the product page's form does, by its key or product link and, for a product with options, the SKU of one variant (from Get Running Room product), and return the cart afterwards: each line with its item id, SKU, options, quantity, prices in Canadian dollars and a review_hash, plus the item count and subtotal. Works as a guest: lines already in the cart stay. Nothing is paid or ordered. An unknown product or variant, or one that is out of stock, fails with an error.

### How do I automatically add to Running Room cart on runningroom.com?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/add_to_cart

### Is there a runningroom.com API to add to Running Room cart?

You do not need one. "Add to Running Room cart" drives the real runningroom.com pages in a browser, so it works whether or not runningroom.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: variant_sku.

### What does it return?

It returns sku, count, lines, currency, subtotal, quantity_in_cart.

### Do I need to be logged in to runningroom.com?

No. It only uses pages of runningroom.com that are reachable without signing in.

### Does it change anything on runningroom.com, or only read data?

It makes changes on runningroom.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/runningroom.com/add_to_cart
