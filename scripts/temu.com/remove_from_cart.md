# Remove item from Temu cart

Automatically remove item from Temu cart on temu.com. Remove one item (one variant, all of its quantity) from the Temu US cart of this browser (no sign-in needed), by the variant id that list_cart_items returns. Returns the item removed, Temu's confirmation and how many items stay in the cart. A variant that is not in the cart is refused with an error and nothing is changed. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Temu sends other browsers to its sign-in page. A guest cart lives in the browser, so run it in the same browser as add_to_cart and list_cart_items.

- Site: temu.com
- Address: `reduck/temu.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/temu.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/temu.com/remove_from_cart
```

## Input

- `sku_id` (string, required): Temu's id of the variant to remove, as list_cart_items (sku_id) or add_to_cart returns it.

## Output

- `sku_id` (string, required): The variant removed.
- `removed` (boolean, required): True when Temu confirmed the removal and the item is no longer in the cart.
- `goods_id` (string, required): The product of the variant removed.
- `remaining_count` (integer, required): Number of items (lines) left in the cart.
- `name` (string | null, optional): Product name as the cart showed it.
- `message` (string | null, optional): Temu's confirmation text, e.g. "Removed successfully".
- `quantity` (integer | null, optional): The quantity the cart held for that variant.

## FAQ

### What does "Remove item from Temu cart" do?

Remove one item (one variant, all of its quantity) from the Temu US cart of this browser (no sign-in needed), by the variant id that list_cart_items returns. Returns the item removed, Temu's confirmation and how many items stay in the cart. A variant that is not in the cart is refused with an error and nothing is changed. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Temu sends other browsers to its sign-in page. A guest cart lives in the browser, so run it in the same browser as add_to_cart and list_cart_items.

### How do I automatically remove item from Temu cart on temu.com?

Ask an AI agent connected to Reduck to run reduck/temu.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/temu.com/remove_from_cart

### Is there a temu.com API to remove item from Temu cart?

You do not need one. "Remove item from Temu cart" drives the real temu.com pages in a browser, so it works whether or not temu.com offers an API for this.

### What information do I need to provide?

Required: sku_id.

### What does it return?

It returns name, sku_id, message, removed, goods_id, quantity, remaining_count.

### Do I need to be logged in to temu.com?

No. It only uses pages of temu.com that are reachable without signing in.

### Does it change anything on temu.com, or only read data?

It makes changes on temu.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/temu.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/temu.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/temu.com/remove_from_cart
