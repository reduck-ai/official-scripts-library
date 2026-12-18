# Remove item from Tracfone cart

Automatically remove item from Tracfone cart on tracfone.com. Remove one line from this browser's Tracfone.com cart, no sign-in needed, by its item id (as tracfone.com/list_cart_items and tracfone.com/add_to_cart return it), with the cart page's own Remove link. Returns the removed line (item id, product id, name, quantity) and the cart after the removal: its lines left, item count and subtotal in USD. An item id that is not in the cart is refused.

- Site: tracfone.com
- Address: `reduck/tracfone.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/remove_from_cart
```

## Input

- `item_id` (string, required): The cart line id, from tracfone.com/list_cart_items or tracfone.com/add_to_cart.

## Output

- `items` (array, required): The cart's lines after the removal.
- `removed` (object, required)
- `cart_count` (integer, required): The sum of the quantities of the lines left.
- `currency` (string, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "Remove item from Tracfone cart" do?

Remove one line from this browser's Tracfone.com cart, no sign-in needed, by its item id (as tracfone.com/list_cart_items and tracfone.com/add_to_cart return it), with the cart page's own Remove link. Returns the removed line (item id, product id, name, quantity) and the cart after the removal: its lines left, item count and subtotal in USD. An item id that is not in the cart is refused.

### How do I automatically remove item from Tracfone cart on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/remove_from_cart

### Is there a tracfone.com API to remove item from Tracfone cart?

You do not need one. "Remove item from Tracfone cart" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Required: item_id.

### What does it return?

It returns items, removed, currency, subtotal, cart_count.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It makes changes on tracfone.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/remove_from_cart
