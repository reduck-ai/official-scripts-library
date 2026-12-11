# Remove a product from the Epson US cart

Automatically remove a product from the Epson US cart on epson.com. Remove one product (all its units) from the browser's Epson US (epson.com) cart by its SKU, as list_cart_items returns it, with the cart's own Delete button. Works on a guest cart. Returns the removed SKU and the cart after: its id, the SKUs left, the item count and the total. A SKU that is not in the cart is refused with the SKUs that are.

- Site: epson.com
- Address: `reduck/epson.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/remove_from_cart
```

## Input

- `sku` (string, required): The SKU of the cart line to remove, as sku in list_cart_items.

## Output

- `removed_sku` (string, required)
- `remaining_skus` (array, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)
- `cart_total` (number | null, optional): The cart total after the removal, as the store states it.
- `item_count` (integer | null, optional): The number of units left in the cart, as the store states it.

## FAQ

### What does "Remove a product from the Epson US cart" do?

Remove one product (all its units) from the browser's Epson US (epson.com) cart by its SKU, as list_cart_items returns it, with the cart's own Delete button. Works on a guest cart. Returns the removed SKU and the cart after: its id, the SKUs left, the item count and the total. A SKU that is not in the cart is refused with the SKUs that are.

### How do I automatically remove a product from the Epson US cart on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/remove_from_cart

### Is there a epson.com API to remove a product from the Epson US cart?

You do not need one. "Remove a product from the Epson US cart" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns cart_id, currency, cart_total, item_count, removed_sku, remaining_skus.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It makes changes on epson.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/remove_from_cart
