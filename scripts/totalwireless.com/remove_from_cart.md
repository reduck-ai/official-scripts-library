# Remove line from Total Wireless cart

Automatically remove line from Total Wireless cart on totalwireless.com. Remove one line from this browser's Total Wireless (totalwireless.com) cart, no sign-in needed, with the cart page's own Delete and its confirmation: by its item id (as totalwireless.com/list_cart_items and totalwireless.com/add_to_cart return it), or by part number, which removes the last line of that part. Returns the removed line (item id, bundle id, part number, name, quantity) and the cart's lines left with their item count. An item id or part number that is not in the cart is refused.

- Site: totalwireless.com
- Address: `reduck/totalwireless.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/totalwireless.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/remove_from_cart
```

## Input

- `item_id` (string, optional): The cart line to remove, by its item id from totalwireless.com/list_cart_items or totalwireless.com/add_to_cart.
- `part_number` (string, optional): Instead of item_id: a part number in the cart (for example TWD5135); its last line is removed.

## Output

- `removed` (object, required): The line the cart removed.
- `items_left` (array, required): The cart's lines after the removal.
- `item_count` (integer, optional): The sum of the quantities of the lines left.

## FAQ

### What does "Remove line from Total Wireless cart" do?

Remove one line from this browser's Total Wireless (totalwireless.com) cart, no sign-in needed, with the cart page's own Delete and its confirmation: by its item id (as totalwireless.com/list_cart_items and totalwireless.com/add_to_cart return it), or by part number, which removes the last line of that part. Returns the removed line (item id, bundle id, part number, name, quantity) and the cart's lines left with their item count. An item id or part number that is not in the cart is refused.

### How do I automatically remove line from Total Wireless cart on totalwireless.com?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/remove_from_cart

### Is there a totalwireless.com API to remove line from Total Wireless cart?

You do not need one. "Remove line from Total Wireless cart" drives the real totalwireless.com pages in a browser, so it works whether or not totalwireless.com offers an API for this.

### What information do I need to provide?

Optional: item_id, part_number.

### What does it return?

It returns removed, item_count, items_left.

### Do I need to be logged in to totalwireless.com?

No. It only uses pages of totalwireless.com that are reachable without signing in.

### Does it change anything on totalwireless.com, or only read data?

It makes changes on totalwireless.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/totalwireless.com/remove_from_cart
