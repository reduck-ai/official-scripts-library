# Remove an item from the AT&T cart

Automatically remove an item from the AT&T cart on att.com. Remove one item (all its units) from the AT&T online store cart of this browser (no sign-in needed), by its SKU or its cart line id as list_cart_items and add_to_cart return them, the way the cart page's remove button does. Returns the item removed and the cart afterwards: its lines with price and quantity, and its totals in USD. An item that is not in the cart is refused.

- Site: att.com
- Address: `reduck/att.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/remove_from_cart
```

## Input

- `sku_id` (string, optional): SKU of the item to remove (sku_id in list_cart_items or add_to_cart), e.g. sku57580v1.
- `line_id` (string, optional): Id of the cart line to remove (line_id in list_cart_items), e.g. li-sku57580v1-1. Give it or sku_id.

## Output

- `cart` (object, required): The cart after the removal, as list_cart_items returns it.
- `removed` (object, required): The cart line that was removed, as the cart showed it before.

## FAQ

### What does "Remove an item from the AT&T cart" do?

Remove one item (all its units) from the AT&T online store cart of this browser (no sign-in needed), by its SKU or its cart line id as list_cart_items and add_to_cart return them, the way the cart page's remove button does. Returns the item removed and the cart afterwards: its lines with price and quantity, and its totals in USD. An item that is not in the cart is refused.

### How do I automatically remove an item from the AT&T cart on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/remove_from_cart

### Is there a att.com API to remove an item from the AT&T cart?

You do not need one. "Remove an item from the AT&T cart" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Optional: sku_id, line_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It makes changes on att.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/remove_from_cart
