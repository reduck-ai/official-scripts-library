# Remove item from Denon cart

Automatically remove item from Denon cart on denon.com. Remove one line from the cart of the Denon US store (denon.com/en-us/cart) in this browser; it needs no sign-in. Give the line id (item_id, as add_to_cart and list_cart_items return it) or the SKU of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its number of items and its subtotal. A line that is not in the cart fails with an error that says so.

- Site: denon.com
- Address: `reduck/denon.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/remove_from_cart
```

## Input

- `sku` (string, optional): The SKU of the line to remove, for example 300609-01-00-101, as list_cart_items returns it. Give item_id or sku.
- `item_id` (string, optional): The cart line id, as add_to_cart (line.item_id) and list_cart_items return it. Give item_id or sku.

## Output

- `removed` (object, required)
- `subtotal` (string | null, optional): The cart subtotal after the removal, as the store writes it; null when the cart is empty.
- `cart_count` (integer | null, optional)

## FAQ

### What does "Remove item from Denon cart" do?

Remove one line from the cart of the Denon US store (denon.com/en-us/cart) in this browser; it needs no sign-in. Give the line id (item_id, as add_to_cart and list_cart_items return it) or the SKU of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its number of items and its subtotal. A line that is not in the cart fails with an error that says so.

### How do I automatically remove item from Denon cart on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/remove_from_cart

### Is there a denon.com API to remove item from Denon cart?

You do not need one. "Remove item from Denon cart" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns removed, subtotal, cart_count.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It makes changes on denon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/remove_from_cart
