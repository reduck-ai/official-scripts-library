# Remove a product from the Bose cart

Automatically remove a product from the Bose cart on bose.com. Remove one line from the Bose US store (bose.com) cart of this browser, whatever its quantity, as the line's trash button and its "Remove Product?" confirmation do. Pass the line's item_id and review_hash from list_cart_items: the removal is refused when the line changed since it was read (another quantity or price), and an item that is not in the cart is refused too, so nothing else is ever removed. Returns the item removed, its product and variant ids and name, the units removed, and the cart's count and subtotal in US dollars afterwards. Works as a guest, with no account.

- Site: bose.com
- Address: `reduck/bose.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/remove_from_cart
```

## Input

- `item_id` (string, required): item_id of the line, from list_cart_items.
- `review_hash` (string, required): review_hash of the same line, from list_cart_items.

## Output

- `item_id` (string, required): The line removed.
- `cart_count` (integer, required): Units left in the cart, as the store's answer counts them.
- `removed_quantity` (integer, required): Quantity the line held.
- `name` (string | null, optional): Product name of the line removed.
- `currency` (string, optional): Always USD.
- `product_id` (string | null, optional): Bose product id of the line removed.
- `variant_id` (string, optional): Variant of the line removed, e.g. SLMC2-SPEAKERWIRELESS-BLK-WW.
- `cart_subtotal` (number | null, optional): Subtotal of the cart afterwards in USD, before shipping and tax, from the store's answer.

## FAQ

### What does "Remove a product from the Bose cart" do?

Remove one line from the Bose US store (bose.com) cart of this browser, whatever its quantity, as the line's trash button and its "Remove Product?" confirmation do. Pass the line's item_id and review_hash from list_cart_items: the removal is refused when the line changed since it was read (another quantity or price), and an item that is not in the cart is refused too, so nothing else is ever removed. Returns the item removed, its product and variant ids and name, the units removed, and the cart's count and subtotal in US dollars afterwards. Works as a guest, with no account.

### How do I automatically remove a product from the Bose cart on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/remove_from_cart

### Is there a bose.com API to remove a product from the Bose cart?

You do not need one. "Remove a product from the Bose cart" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Required: item_id, review_hash.

### What does it return?

It returns name, item_id, currency, cart_count, product_id, variant_id, cart_subtotal, removed_quantity.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It makes changes on bose.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/remove_from_cart
