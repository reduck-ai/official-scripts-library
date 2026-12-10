# Remove from the cart of the Acer US store

Automatically remove from the cart of the Acer US store on acer.com. Remove one line from the cart of this browser in the Acer US store (store.acer.com/en-us), signed out: by its cart item id (from list_cart_items or add_to_cart) or by its part number. Returns the line removed and the cart after the removal (lines, item count, subtotal). An item id or part number that is not in the cart is refused, and nothing is removed.

- Site: acer.com
- Address: `reduck/acer.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/remove_from_cart
```

## Input

- `sku` (string, optional): The part number of the product whose line to remove, for example UM.HX2AA.201. Give item_id or sku.
- `item_id` (string, optional): The id of the cart line, as list_cart_items or add_to_cart return it. Give item_id or sku.

## Output

- `cart` (object, required)
- `removed` (any, required)

## FAQ

### What does "Remove from the cart of the Acer US store" do?

Remove one line from the cart of this browser in the Acer US store (store.acer.com/en-us), signed out: by its cart item id (from list_cart_items or add_to_cart) or by its part number. Returns the line removed and the cart after the removal (lines, item count, subtotal). An item id or part number that is not in the cart is refused, and nothing is removed.

### How do I automatically remove from the cart of the Acer US store on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/remove_from_cart

### Is there a acer.com API to remove from the cart of the Acer US store?

You do not need one. "Remove from the cart of the Acer US store" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It makes changes on acer.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/remove_from_cart
