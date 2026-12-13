# Remove item from Polk Audio cart

Automatically remove item from Polk Audio cart on polkaudio.com. Remove one line from the cart of the Polk Audio US store (polkaudio.com/en-us/cart) in this browser; it needs no sign-in. Give the line id (item_id, as list_cart_items returns it, or line.line_id of add_to_cart) or the SKU of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its number of items and its subtotal. A line that is not in the cart fails with an error that says so.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/remove_from_cart
```

## Input

- `sku` (string, optional): The SKU of the line to remove, for example 300443-01-00-101, as list_cart_items returns it. Give item_id or sku.
- `item_id` (string, optional): The cart line id, as list_cart_items (item_id) and add_to_cart (line.line_id) return it. Give item_id or sku.

## Output

- `removed` (object, required)
- `subtotal` (string | null, optional): The cart subtotal after the removal, as the store writes it; null when the cart is empty.
- `cart_count` (integer, optional): The sum of the quantities of the lines left.

## FAQ

### What does "Remove item from Polk Audio cart" do?

Remove one line from the cart of the Polk Audio US store (polkaudio.com/en-us/cart) in this browser; it needs no sign-in. Give the line id (item_id, as list_cart_items returns it, or line.line_id of add_to_cart) or the SKU of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its number of items and its subtotal. A line that is not in the cart fails with an error that says so.

### How do I automatically remove item from Polk Audio cart on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/remove_from_cart

### Is there a polkaudio.com API to remove item from Polk Audio cart?

You do not need one. "Remove item from Polk Audio cart" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns removed, subtotal, cart_count.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It makes changes on polkaudio.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/remove_from_cart
