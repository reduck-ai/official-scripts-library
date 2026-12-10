# Remove item from BuyDig cart

Automatically remove item from BuyDig cart on buydig.com. Remove one line from the BuyDig.com cart of this browser (no sign-in needed), by the SKU of a product or the code of a protection plan, as list_cart_items returns them, with the cart's own Remove button. Returns the lines left (SKU and quantity), the item count and the subtotal. A SKU not in the cart is refused with the SKUs that are. When the site keeps the line after the Remove (BuyDig does this for a product listed after a protection plan line), the run fails and says so.

- Site: buydig.com
- Address: `reduck/buydig.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/remove_from_cart
```

## Input

- `sku` (string, required): SKU of the product, or code of the protection plan, to remove, as list_cart_items returns it.

## Output

- `items` (array, required)
- `removed` (string, required)
- `item_count` (integer | null, optional)
- `subtotal_text` (string | null, optional)

## FAQ

### What does "Remove item from BuyDig cart" do?

Remove one line from the BuyDig.com cart of this browser (no sign-in needed), by the SKU of a product or the code of a protection plan, as list_cart_items returns them, with the cart's own Remove button. Returns the lines left (SKU and quantity), the item count and the subtotal. A SKU not in the cart is refused with the SKUs that are. When the site keeps the line after the Remove (BuyDig does this for a product listed after a protection plan line), the run fails and says so.

### How do I automatically remove item from BuyDig cart on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/remove_from_cart

### Is there a buydig.com API to remove item from BuyDig cart?

You do not need one. "Remove item from BuyDig cart" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns items, removed, item_count, subtotal_text.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It makes changes on buydig.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/remove_from_cart
