# Remove from Panasonic cart

Automatically remove from Panasonic cart on panasonic.com. Remove one line from this browser's cart on the Panasonic US store (shop.panasonic.com), whatever its quantity, as the cart page's Remove link does. Pass the line's item_id and review_hash from list_cart_items: the removal is refused when the line changed since it was read (another quantity or price), with the line as it is now and its new hash, and a line that is not in the cart is refused too, so nothing else is ever removed. Returns the line removed (item id, variant id, name, units removed) and the cart's count and subtotal in US dollars afterwards. Works as a guest, with no account. Nothing is paid or ordered.

- Site: panasonic.com
- Address: `reduck/panasonic.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/remove_from_cart
```

## Input

- `item_id` (string, required): item_id of the line, from list_cart_items (or line_key from add_to_cart).
- `review_hash` (string, required): review_hash of the same line, from list_cart_items.

## Output

- `item_id` (string, required)
- `removed_quantity` (integer, required)
- `title` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer, optional)
- `product_id` (string | null, optional)
- `variant_id` (string, optional)
- `cart_subtotal` (number | null, optional): In USD, after the removal.
- `variant_title` (string | null, optional)

## FAQ

### What does "Remove from Panasonic cart" do?

Remove one line from this browser's cart on the Panasonic US store (shop.panasonic.com), whatever its quantity, as the cart page's Remove link does. Pass the line's item_id and review_hash from list_cart_items: the removal is refused when the line changed since it was read (another quantity or price), with the line as it is now and its new hash, and a line that is not in the cart is refused too, so nothing else is ever removed. Returns the line removed (item id, variant id, name, units removed) and the cart's count and subtotal in US dollars afterwards. Works as a guest, with no account. Nothing is paid or ordered.

### How do I automatically remove from Panasonic cart on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/remove_from_cart

### Is there a panasonic.com API to remove from Panasonic cart?

You do not need one. "Remove from Panasonic cart" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Required: item_id, review_hash.

### What does it return?

It returns title, item_id, currency, cart_count, product_id, variant_id, cart_subtotal, variant_title, removed_quantity.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It makes changes on panasonic.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/remove_from_cart
